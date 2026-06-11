# Research: sources/bpf-next/arch/arm64/lib/copy_page.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/copy_page.S`
Optimized page copy primitive exported as `copy_page`, with MOPS fast path and otherwise a fully unrolled 128-byte streaming loop. It depends on page alignment and alternative patching; integration is page migration/copy logic such as `copy_highpage()`. Risk is mainly architectural feature dispatch; the non-MOPS path is intentionally register-heavy but straightforward.
