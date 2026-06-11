# Research: sources/binutils-gdb/gdb/arm-fbsd-tdep.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arm-fbsd-tdep.c`
- Purpose: FreeBSD/ARM ABI glue: regset mappings, sigtramp unwinding, auxv-based tdesc selection, TLS address resolution, and OS ABI registration.
- Important symbols: `arm_fbsd_gregmap`, `arm_fbsd_vfpregmap`, `arm_fbsd_tls_regmap`, `arm_fbsd_sigframe`, `arm_fbsd_*_regset`, `arm_fbsd_read_description_auxv`, `arm_fbsd_get_thread_local_address`, and `arm_fbsd_init_abi`.
- Dependencies/integration: depends on ARM/AArch32 tdep code, FreeBSD ABI helpers, auxv parsing, tramp-frame machinery, and solib SVR4 helpers. It installs regset-section iteration, core-description reading, sigframe unwinder, TLS hooks, and software single-step.
- Risks/study notes: signal-frame offsets and structure comments are tightly coupled to FreeBSD kernel/user ABI layouts. The code explicitly avoids `.reg2` VFP notes because FreeBSD cores contain zero-filled FP data there, using `.reg-arm-vfp` instead.
