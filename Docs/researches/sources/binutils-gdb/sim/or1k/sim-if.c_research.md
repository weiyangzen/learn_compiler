# Research: sources/binutils-gdb/sim/or1k/sim-if.c

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/or1k/sim-if.c`
OR1K simulator frontend entry points: lifecycle management, CLI option parsing, architecture setup, memory provisioning, descriptor/disassembler initialization, and inferior startup PC selection. Important configuration symbols are the default OR1K SPR-like values (`or1k_default_vr`, `or1k_default_upr`, `or1k_default_cpucfgr`), custom options `--or1k-vr`, `--or1k-upr`, `--or1k-cpucfgr`, and the delay-slot/no-delay synchronization with `bfd_mach_or1knd` via `SPR_FIELD_MASK_SYS_CPUCFGR_ND`. It depends on the generic sim framework (`sim_state_alloc`, `sim_parse_args`, `sim_config`, `sim_cpu_alloc_all_extra`), BFD for program metadata, and CGEN CPU description setup (`or1k_cgen_cpu_open_1`, `or1k_cgen_init_dis`). Risks are global mutable option state (`or1k_*` statics), host-wide endianness assumption set to big-endian, and the fact that architectural delay-slot mode is silently rewritten from the loaded binary, which affects semantic behavior later.
