# Research: sources/bpf-next/arch/mips/kernel/vpe.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/vpe.c`
- Purpose: VPE loader core that owns VPE/TC objects, ELF image buffering, relocation/loading, symbol discovery, device file operations, and notification hookup.
- Important symbols/config: `struct vpe_control vpecontrol`, `get_vpe()/get_tc()/alloc_vpe()/alloc_tc()`, program memory helpers, ELF relocation handlers (`apply_r_mips_*`), `vpe_elfload()`, `vpe_open()/release()/write()`, exports `vpe_get_shared()` and `vpe_notify()`. `CONFIG_MIPS_VPE_LOADER_MT` gates release-time load/run.
- Dependencies/integration: reuses Linux module-style ELF section layout/relocation ideas, depends on `asm/vpe.h` object types and `vpe_module_init()/exit()` from `vpe-mt.c`, and exposes `/dev/vpe1` via `vpe_fops`.
- Risks/study notes: loader trusts a narrow relocation set and custom `_gp` handling; bugs here affect executable correctness silently. `get_vpe()` matches `VPE_MODULE_MINOR` instead of passed `minor`, so this file effectively assumes a single device. Memory ownership across failed loads merits attention.
