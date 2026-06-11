# Research: sources/bpf-next/tools/testing/selftests/mm/pkey-x86.h

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pkey-x86.h`
Purpose: x86/i386-specific pkey definitions for PKRU-based tests. Important symbols are PKRU accessors `__read_pkey_reg()`/`__write_pkey_reg()`, CPUID-based `cpu_has_pkeys()`, XSAVE helpers `cpu_max_xsave_size()` and `pkey_reg_xstate_offset()`, and x86-specific constants like `XSTATE_PKEY`, `PKEY_REG_ALLOW_NONE`, and trap register indices. Dependencies are inline assembly, CPUID intrinsics, XSAVE state layout, and generic helpers like `read_ptr()`/`expected_pkey_fault()`. Study notes: this header is what enables the ptrace/xstate tests in `protection_keys.c`; the code assumes PKRU lives in XSTATE leaf 9 and that XCR0 already exposes it.
