# Research: sources/bpf-next/arch/parisc/kernel/hpmc.S

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/hpmc.S`
- Purpose: real-mode High Priority Machine Check handler. It tries to salvage diagnostic state, reset I/O, initialize console IODC, then resume into the normal trap path in virtual mode with trap code `1`.
- Important symbols/config: `os_hpmc` is the entry; `hpmc_iodc_buf`, `hpmc_raddr`, and `hpmc_pim_data` are dedicated BSS buffers; it calls `PDC_PIM_HPMC`, `PDC_IO`, `PDC_IODC_READ`, then the loaded IODC `ENTRY_INIT_MOD_DEV`, and finally jumps to `intr_save`.
- Dependencies: depends on PDCE_PROC entry in `arg0`, page-zero console offsets, `swapper_pg_dir`, and trap/PSW macros. It reuses `toc_stack` as the HPMC stack because IODC requires a large stack.
- Integration role: gives the kernel a chance to preserve PIM state and produce useful diagnostics instead of immediately hard resetting on machine checks.
- Risks/study notes: comments explicitly call out missing MP synchronization and limited safety checking before returning to the fault path; it deliberately invalidates the handler checksum to block nested HPMCs; if any firmware step fails it falls back to PDC broadcast reset, then to a raw I/O broadcast register reset.
