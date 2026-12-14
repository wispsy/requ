# Verification

From a clean checkout with CPython 3.14, run `python scripts/verify.py`.
The exact wheel locks pin the verification environment, and the reports record
the checked commit, platform, Peaches lint/test results and artifact hashes.
The wheel and source archive are tested in separate fresh environments.

On GitHub, dispatch **CI 🍑** manually. On GitLab, start a branch pipeline in
the UI and play **CI 🍑**. Ordinary pushes and pull requests do not start jobs.
Ruff, pytest and uv may be used independently for local comparisons; they are
not hosted CI dependencies.

PyPI publishing is a distinct GitHub dispatch on a protected version tag.
Publishing is off unless explicitly selected; this does not republish old versions.
