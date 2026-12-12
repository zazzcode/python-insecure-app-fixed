# RF-001 Update the inputs that control the compiled environments

## Problem and options

PyPI via pip-audit reports GHSA-hq85-5cpj-mr62 for uv,
GHSA-gmj6-6f8f-6699 for Jinja2 and GHSA-7f5h-v6xp-fcq8 for Starlette,
among other associations. The checked-in inputs specify ranges. The
justfile compiles them into ignored hashed files and uses Python 3.13.
Auditing only the committed files cannot establish the installed graph.

Test the native proposal of Jinja2 3.1.6, uv 0.13.4 and Starlette 1.3.1
against the existing FastAPI constraint. Reject an incompatible graph.
Instead update the uv and Jinja2 minor lines with those minimums and
use FastAPI 0.168.x with its supported Starlette range. Keep the standard
extra and Requests range. Leave the compiler outputs ignored. Check the
new compiler on a fresh resolution and record changed transitive versions.

## Compatibility and acceptance

Align the README with the Python 3.13 environment selected by the project.
The FastAPI line requires at least 3.11. The owner must accept retiring
the older 3.9 claim and confirm deployment images before integration.
Do not change the service, scripts, plugins, test assertions or workflows.

Verify both clean environments from hashes, inspect installed edges,
and compare the unchanged baseline and updated graph in both Audit scopes.
Keep unpinned source holds and generated evidence separate. In app/main.py
exercise the root HTML response, custom name, mocked normal and failing
IP lookup and method rejection. Retain tests/test_main.py and require a
nonempty run and an intentionally failing control. Preserve the response
contract. Reopen design review for caller changes. Revert the input and
documentation patch and regenerate with the old compiler to roll back.
Retain the previous hashed files privately for reproducible recovery.
