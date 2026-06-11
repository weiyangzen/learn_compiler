# Research: sources/bpf-next/tools/testing/selftests/kexec/kexec_common_lib.sh

Source group: `group-004621-0eb36ac0bd3b`
Grouped report: `Docs/researches/groups/group-004621-0eb36ac0bd3b_research.md`

## `sources/bpf-next/tools/testing/selftests/kexec/kexec_common_lib.sh`
- Purpose: shared shell library for kexec selftests covering logging, root checks, kernel-config discovery, secure boot detection, securityfs/IMA policy inspection, and common exit semantics.
- Important symbols: `log_*`, `get_kconfig()`, `kconfig_enabled()`, `get_secureboot_mode()`, `check_ima_policy()`, `mount_securityfs()`, globals `IKCONFIG`, `KERNEL_IMAGE`, `SECURITYFS`.
- Dependencies/config: `/proc/config.gz`, `/lib/modules/.../config`, `extract-ikconfig`, `configs.ko`, EFI vars, powerpc device tree secure boot flag, `securityfs`, and IMA policy file.
- Integration role: abstracts environment discovery so individual kexec tests can focus on pass/fail logic around signature enforcement.
- Risks: many probes mutate system state (`modprobe configs`, mounting `securityfs`); string comparisons use `==` in `/bin/sh`, which assumes a shell with that extension. Temporary config path is fixed in `/tmp/config-$(uname -r)`.
- Study notes: `kconfig_enabled()` returns `1` when found and `0` otherwise, opposite of typical shell success conventions; callers consistently rely on `$?`.
