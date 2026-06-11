# Research: sources/bpf-next/arch/loongarch/include/asm/string.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/string.h`
- Purpose/keys: declares arch `memset/memcpy/memmove` for 64-bit and redirects to unsanitized `__mem*` versions for non-instrumented KASAN files.
- Deps/role: performance and sanitizer integration surface for core memory routines.
- Risks/notes: KASAN redirection plus `__NO_FORTIFY` avoids recursion/instrumentation mismatches; only 64-bit provides arch routines here.
