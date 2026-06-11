# Research: sources/bpf-next/crypto/fips.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/fips.c`
- Purpose: provides kernel-global FIPS mode state and a failure notifier path. `fips_enabled` is exported, boot-configurable via `fips=` kernel cmdline, and exposed under `/proc/sys/crypto/`.
- Important symbols/configuration: `fips_enable()` parses `fips=0|1`; `FIPS_MODULE_NAME` comes from `CONFIG_CRYPTO_FIPS_NAME`; `FIPS_MODULE_VERSION` uses either `CONFIG_CRYPTO_FIPS_VERSION` or `UTS_RELEASE`; `fips_fail_notif_chain` and `fips_fail_notify()` provide an atomic notifier hook for crypto failures only when FIPS mode is active.
- Dependencies/integration: depends on sysctl registration, notifier infrastructure, and generated kernel release headers. Other crypto code can gate behavior on `fips_enabled` or subscribe to `fips_fail_notif_chain`.
- Risks/study notes: this file is policy/state plumbing, not cryptography. Study how FIPS behavior propagates: many other files in this group branch on `fips_enabled` for stricter key checks, self-test panics, or health-test handling.
