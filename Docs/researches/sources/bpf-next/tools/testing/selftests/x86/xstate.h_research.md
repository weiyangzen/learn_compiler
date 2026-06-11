# Research: sources/bpf-next/tools/testing/selftests/x86/xstate.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/xstate.h`
Purpose: shared definitions/helpers for xstate selftests, including xfeature enumeration, XSAVE buffer layout, CPUID queries, and randomized buffer manipulation. Important symbols/config: `enum xfeature`, `struct xsave_buffer`, `xsave()/xrstor()`, `get_xbuf_size()`, `get_xstate_info()`, `_fpx_sw_bytes` accessors, and `set_rand_data()`. Dependencies/integration: bridges kernel ABI constants and userspace tests; includes `kselftest.h` and assumes x86 CPUID/XSAVE instructions. Risks/study notes: buffer offsets (`XSAVE_HDR_OFFSET`, `SW_BYTES_OFFSET`) are ABI-critical; wrong assumptions here invalidate all higher-level xstate tests.
