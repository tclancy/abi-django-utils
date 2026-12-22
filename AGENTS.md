# abi-django-utils

Shared Django settings, security defaults and test helpers used by several Django apps.

## Commands

```bash
uv sync --all-groups
uv run pytest
uv run ruff check src/ tests/
uv run ruff format --check src/ tests/
```

## Where things are

- `src/abi_django_utils/` has one module per topic: `env`, `defaults`, `tls_proxy`, `sentry`, `oidc`, `brute_force`, `geo_gate`, `password_audit`, `queryguard`.
- `README.md` documents each module and why its defaults are what they are.

## Rules

- Work on a branch and open a pull request. Do not push to `main`.
- **Apps install this from `main`**, so a merged change reaches each one the next time it updates its lock file. Treat a changed default as a breaking change and say so in the pull request.
- Keep Sentry, OIDC and axes as optional extras. The base package needs only Django and WhiteNoise.
- The package supports Python 3.11 and Django 4.2 and later.
- `password_audit` never prints, logs or returns the password it matched. Keep it that way.
- Update the README when a setting or default changes.
