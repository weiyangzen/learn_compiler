# Research: sources/bpf-next/security/ipe/Makefile

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/Makefile`
- Purpose: build rules for IPE objects and generated boot policy source.
- Important symbols/config: `quiet_cmd_polgen`/`cmd_polgen`; generated target `boot_policy.c`; object list for core IPE; optional `policy_tests.o` under `CONFIG_SECURITY_IPE_KUNIT_TEST`.
- Dependencies/config: requires `scripts/ipe/polgen/polgen` and `CONFIG_IPE_BOOT_POLICY`.
- Integration role: ties Kconfig boot policy selection to a generated C source compiled into the kernel.
- Risks/study notes: generated `boot_policy.c` is a build artifact and explicitly cleaned; failures in `polgen` would break IPE builds even before C compilation.
