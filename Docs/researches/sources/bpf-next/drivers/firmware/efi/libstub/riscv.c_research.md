# Research: sources/bpf-next/drivers/firmware/efi/libstub/riscv.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/riscv.c`
- Purpose: RISC-V EFI boot implementation: discover boot hartid and jump into the kernel with MMU off.
- Important symbols/config: `hartid`, `get_boot_hartid_from_fdt()`, `get_boot_hartid_from_efi()`, `check_platform_features()`, weak `stext_offset()`, `efi_enter_kernel()`.
- Dependencies: RISC-V boot protocol, DT config table, libfdt, CSR access.
- Integration role: arch handoff endpoint for the common FDT-based stub flow.
- Risks/study notes: hartid discovery falls back from EFI protocol to `/chosen/boot-hartid`; wrong or missing hartid makes boot unsupported; `efi_enter_kernel()` assumes the standard RISC-V register contract (`a0=hartid`, `a1=fdt`).
