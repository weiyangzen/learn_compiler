# Research: sources/bpf-next/arch/arm64/kernel/rsi.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/rsi.c`
Purpose: Realm Service Interface initialization and protected-memory integration for arm64 confidential-computing “Realm” guests. Key symbols: `config`, `prot_ns_shared`, static key `rsi_present`, `cc_platform_has()`, `arm64_rsi_init()`, `arm64_rsi_is_protected()`, and `realm_ioremap_hook()`. Dependencies: SMCCC/RSI ABI calls, memblock memory iteration, encryption pgprot helpers, platform-device registration, and memory-encryption ops registration. Integration: negotiates RSI ABI, marks guest memory protected, exposes protected-vs-shared mapping policy, and enables a platform device to bind higher-level RSI consumers. Risks/study notes: failure to transition memory to protected state is fatal by design; `arm64_rsi_is_protected()` walks RIPAS state granule-by-granule and treats `RSI_RIPAS_EMPTY` as untrusted/shared.
