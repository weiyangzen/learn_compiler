# Research: sources/bpf-next/arch/x86/include/asm/pkru.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pkru.h`
Defines PKRU bit semantics and inline PKRU accessors: read/write/default reset plus `__pkru_allows_read/write()`. Depends on `cpu_feature_enabled(X86_FEATURE_OSPKE)` and `rdpkru/wrpkru` intrinsics. Integration role: runtime enforcement/readout primitive used by paging and userspace protection checks. Study note: `write_pkru()` avoids redundant writes because WRPKRU is treated as relatively expensive.
