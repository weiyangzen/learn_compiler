# Research: sources/bpf-next/arch/riscv/kernel/cpufeature.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cpufeature.c`
- Purpose: full ISA extension discovery, validation, dependency resolution, hwcap computation, vendor-extension aggregation, vector setup, and runtime alternative patch gating.
- Important symbols: global `elf_hwcap`, `riscv_isa` bitmap, per-CPU `hart_isa`, huge `riscv_isa_ext[]` descriptor table, `riscv_fill_hwcap()`, `riscv_resolve_isa()`, `riscv_cpufeature_patch_func()`.
- Dependencies: DT/ACPI ISA data, SBI vendor IDs, vector setup, user CFI config, T-Head vendor extension helpers, ghostwrite mitigation, text patching, alternative framework.
- Integration role: one of the core RISC-V bringup files; many subsystems consume its bitmaps/hwcaps, and it drives early mitigation and vector sizing.
- Risks: behavior is highly order-sensitive. Validation callbacks can defer on dependencies, DT fallback may widen accepted firmware formats, and the T-Head special case strips ambiguous `v` exposure based on vendor/arch IDs. Alternative patching must happen after final feature state is settled.
- Study notes: common ISA across harts is intersected into `riscv_isa` and `elf_hwcap`; per-hart extras stay in `hart_isa`. `ghostwrite_enable_mitigation()` is intentionally called immediately after ext-list parsing so `xtheadvector` can be disabled before alternatives.
