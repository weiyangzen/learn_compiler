# Research: sources/bpf-next/fs/nls/nls_iso8859-6.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-6.c`
Implements `iso8859-6` (Arabic) with direct mappings for Arabic letters and Arabic-Indic digits, using reverse pages `page00` and `page06`. Important symbols are the sparse `charset2uni` holes for undefined positions and `page06` entries for Arabic punctuation/letters/digits. Integration is standard NLS registration. Risks/study notes: there is no shaping or contextual Arabic behavior, only code-point translation; case tables are effectively identity-like because Arabic has no case in this encoding; undefined positions and NUL handling still return `-EINVAL`.
