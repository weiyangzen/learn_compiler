# Research: sources/bpf-next/security/tomoyo/Kconfig

Source group: `group-004203-9cd942961e08`
Grouped report: `Docs/researches/groups/group-004203-9cd942961e08_research.md`

## `sources/bpf-next/security/tomoyo/Kconfig`

Kconfig definitions for the TOMOYO LSM and its built-in policy/audit defaults.

Purpose and integration role:
- Declares the feature gate `CONFIG_SECURITY_TOMOYO` and several policy/audit tuning options that shape build-time behavior across the TOMOYO subsystem.
- Controls whether TOMOYO depends on a userspace loader or activates from built-in policy only.

Important symbols/configuration:
- `SECURITY_TOMOYO`: main boolean; depends on `SECURITY` and `NET`, selects `SECURITYFS`, `SECURITY_PATH`, `SECURITY_NETWORK`.
- `SECURITY_TOMOYO_MAX_ACCEPT_ENTRY`: default per-learning-mode append cap.
- `SECURITY_TOMOYO_MAX_AUDIT_LOG`: default in-memory audit log cap, relevant to `audit.c`.
- `SECURITY_TOMOYO_OMIT_USERSPACE_LOADER`: activates without invoking userspace policy loader.
- `SECURITY_TOMOYO_POLICY_LOADER` and `SECURITY_TOMOYO_ACTIVATION_TRIGGER`: default paths, disabled when loader omission is enabled.
- `SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING`: fuzzing-oriented mode; selects omit-loader and relaxes runtime policy modification checks.

Dependencies:
- Consumed by TOMOYO source/build logic, especially `Makefile` and runtime policy loading code outside this prompt.
- `MAX_AUDIT_LOG` directly informs the meaning of audit queue limits exposed in `audit.c`.

Risks:
- `INSECURE_BUILTIN_SETTING` explicitly weakens security invariants; research notes should treat it as a testing-only build.
- Loader omission materially changes boot-time activation timing and trust model.
- `NET` dependency signals TOMOYO expects networking support even though this file alone does not explain why.

Study notes:
- Read together with `security/tomoyo/Makefile` for build-time effects.
- Separate “policy source availability” concerns from “activation timing” concerns; they are split across distinct Kconfig options.
