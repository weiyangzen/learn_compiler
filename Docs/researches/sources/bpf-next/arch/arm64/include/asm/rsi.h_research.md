# Research: sources/bpf-next/arch/arm64/include/asm/rsi.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/rsi.h`
Purpose: higher-level Realm Services Interface helpers and presence detection. Key symbols are static key `rsi_present`, `is_realm_world()`, `arm64_rsi_is_protected()`, and range-state helpers that convert memory to protected/shared with different destroyed-page policies. Integration: bridges generic arm64 code to Realm services; risk is the loop in `rsi_set_memory_range()` trusting `top` monotonicity and rejecting malformed firmware replies with `-EINVAL`.
