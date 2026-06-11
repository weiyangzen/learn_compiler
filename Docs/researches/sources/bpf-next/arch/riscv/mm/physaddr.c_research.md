# Research: sources/bpf-next/arch/riscv/mm/physaddr.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/mm/physaddr.c`
- Purpose: RISC-V MM helpers for virtual/physical address translation, with kernel-space boundary checks before using the raw VA->PA conversion.
- Important symbols: `__virt_to_phys()` warns on non-linear/non-kernel mappings via `WARN`; `__phys_addr_symbol()` enforces kernel-image-only use with `VIRTUAL_BUG_ON`; `linear_mapping_va_to_pa()` / `linear_mapping_pa_to_va()` require `kernel_map.va_pa_offset`.
- Dependencies: relies on `kernel_map`, `is_linear_mapping()`, `is_kernel_mapping()`, `__va_to_pa_nodebug()`, and page/section architecture headers; all four helpers are exported.
- Integration/risk/study notes: these are core arch hooks used by generic kernel code and possibly modules; misuse is detectable only in debug/assertion paths, and the linear-mapping helpers hard-fail if the mapping offset is unset.
