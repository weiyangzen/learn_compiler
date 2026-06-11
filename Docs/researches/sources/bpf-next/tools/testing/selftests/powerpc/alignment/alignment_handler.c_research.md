# Research: sources/bpf-next/tools/testing/selftests/powerpc/alignment/alignment_handler.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/alignment/alignment_handler.c`
Purpose: compare native versus emulated behavior of alignment-faulted loads/stores against cache-inhibited memory mappings. Key machinery is the signal-based fault skipper `sighandler()`, the macro-generated test families (`TEST`, `TESTP`, `LOAD_*`, `STORE_*`), the `do_test()` copy/compare loop, and HWCAP-gated suites for VSX/VMX/integer/FP/prefix instructions. Dependencies are `utils.h`, `instructions.h`, cache-inhibited memory from `/dev/fb0` or a user-supplied mapping, and Power-specific ucontext layout; risks are hardware specificity, dependence on working CI memory mappings, and intentionally broad inline-assembly surface area.
