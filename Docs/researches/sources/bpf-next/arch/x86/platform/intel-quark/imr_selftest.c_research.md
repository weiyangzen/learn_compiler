# Research: sources/bpf-next/arch/x86/platform/intel-quark/imr_selftest.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel-quark/imr_selftest.c`
Boot-time self-test for the IMR API, probing zero-sized allocations, overlap rejection, special cases at address 0, and add/remove sanity. It depends directly on exported `imr_add_range()`/`imr_remove_range()` and Quark CPU detection; integration is `device_initcall()` gated by matching CPU. Study note: the tests validate several overlap shapes but do not exercise the “new range fully contains old range” case visible in `imr.c`.
