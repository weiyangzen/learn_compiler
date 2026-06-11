# Research: sources/bpf-next/arch/riscv/kernel/hibernate.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/hibernate.c`
- Purpose: high-level RISC-V hibernation suspend/resume support, including header save/restore, temporary page-table construction, and relocated restore-code setup.
- Important symbols: `sleep_cpu`, `resume_pg_dir`, `hibernate_cpu_context`, `resume_hdr`, `arch_hibernation_header_save/restore()`, `swsusp_arch_suspend()`, `swsusp_arch_resume()`.
- Dependencies: suspend core, CPU bringup/freezing, SATP/CSR save helpers, safe-page allocator, page table walking helpers, cache/TLB flushing.
- Integration role: arch backend for swsusp/hibernate on RISC-V.
- Risks: restores require same-kernel build identity via `uts_version`, same known hart, and a carefully crafted executable/writable temporary linear map. Temporary mapping code walks multiple page-table levels manually; mistakes here would break resume or corrupt memory.
- Study notes: the header stores `hartid`, `saved_satp`, and `__hibernate_cpu_resume` address. Resume maps the entire linear region writable+executable, then separately ensures the final resume function remains mapped across SATP switch.
