# Research: sources/bpf-next/arch/parisc/kernel/head.S

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/head.S`
- Purpose: low-level kernel entry path for the boot CPU and SMP secondary CPUs. It clears BSS, captures bootloader args, builds initial page tables, switches to virtual mode, installs interrupt vectors, and enters `start_parisc`/`smp_callin`.
- Important symbols/config: `boot_args` stores the four bootloader args; `parisc_kernel_start` is the main entry; startup page-table population uses `swapper_pg_dir`, `pmd0`, `pg0`, and `_PAGE_KERNEL_RWX`; `common_stext` is shared boot/secondary setup; `smp_slave_stext` is the AP path; `fault_vector_11` vs `fault_vector_20` selection depends on CPU generation; 64-bit builds also initialize `_mcount` function descriptor state for function tracing.
- Dependencies: hard dependence on page-zero firmware fields (`MEM_PDC_LO/HI`, console fields, rendezvous slots), assembler macros from `asm/assembly.h`, and layout constants from `asm-offsets.h`, `pgtable.h`, and `psw.h`.
- Integration role: this is the bridge from firmware/bootloader physical execution to Linux virtual execution. It also writes SMP rendezvous addresses back into page zero for firmware-assisted CPU startup.
- Risks/study notes: the code mixes PA1.1 and PA2.0/wide-mode transitions carefully; early 64-bit mode switch and PDC default-PSW setup are critical for Superdome/PAT behavior; page-table initialization only maps an initial window and assumes later C code will remap fully; failure paths print via raw IODC with hand-built call frames.
