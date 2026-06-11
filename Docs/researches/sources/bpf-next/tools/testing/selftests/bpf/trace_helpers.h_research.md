# Research: sources/bpf-next/tools/testing/selftests/bpf/trace_helpers.h

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/trace_helpers.h`
- Purpose: public interface for the trace helper utilities plus small portability macros.
- Important symbols/config: `SYS_PREFIX` varies by architecture for syscall symbol naming; `ALIGN` helpers; `struct ksym`, `struct ksyms`; function-pointer typedefs `ksym_cmp_t` and `ksym_search_cmp_t`; exported APIs for kallsyms loading/search, trace pipe reading, offset/build-id helpers, and filtered symbol/address collection.
- Dependencies/integration: includes `bpf/libbpf.h`; consumers use this header to share symbol-cache structures with `trace_helpers.c`.
- Risks/study notes: `struct ksym.addr` is `long`, so callers implicitly depend on host word size matching expected address width. This header is the contract for many tracing selftests.
