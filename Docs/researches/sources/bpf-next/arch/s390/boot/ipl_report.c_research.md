# Research: sources/bpf-next/arch/s390/boot/ipl_report.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/ipl_report.c`
- Purpose: parses the s390 IPL report early in boot, extracts secure-IPL certificate/component report blocks, and preserves/copies them into bootdata so later kernel code can access them after decompressor memory is freed.
- Important symbols: preserved bootdata `ipl_secure_flag`, `ipl_cert_list_addr/size`, transient `early_ipl_comp_list_addr/size`, globals `certs`, `comps`, `ipl_report_needs_saving`; `for_each_rb_entry()` bounds iteration by `rb->len`; `read_ipl_report()` locates `IPL_RBT_CERTIFICATES` and `IPL_RBT_COMPONENTS`; `save_ipl_cert_comp_list()` allocates `RR_CERT_COMP_LIST`, copies entries, then frees `RR_IPLREPORT`.
- Dependencies/integration: relies on lowcore IPL parmblock pointer, `ipl_block_valid`/`ipl_block.hdr.flags`, `physmem_reserve/alloc/free`, and `intersects()` for reservation conflict checks via `physmem_info.c`.
- Risks/study notes: entry walking trusts on-boot structure lengths and only does coarse bounds checks; certificate payloads are copied from physical addresses recorded in report entries, so correctness depends on reserving report memory until `save_ipl_cert_comp_list()` runs.
