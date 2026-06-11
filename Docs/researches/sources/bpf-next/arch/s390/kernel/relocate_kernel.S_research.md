# Research: sources/bpf-next/arch/s390/kernel/relocate_kernel.S

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/relocate_kernel.S`
Purpose: relocation stub used for kexec-style kernel moves; it copies pages from source to destination according to an entry list and then triggers a restart via `diag 0x308`.

- Inputs are `%r2` first `kimage_entry_t`, `%r3` optional jump/start address, `%r4` diag subcode. The loop decodes tagged entries for destination pages, indirection pages, source pages, and done.
- Copying is page-granular using `mvcle` with `PAGE_SIZE`; addresses are masked with `0xf000`, matching the tagged entry encoding described in comments.
- On completion, if `%r3` is non-zero, the code patches a PSW template (`load_psw`) into absolute address 0 before issuing `diag 0x308`.
- Exported binary metadata includes `relocate_kernel_len`, computed from the local label span.
- Risks: the routine assumes the exact tagged-entry format and absolute-address restart mechanics; failure paths are effectively nonexistent, which is normal for this relocation stage.
