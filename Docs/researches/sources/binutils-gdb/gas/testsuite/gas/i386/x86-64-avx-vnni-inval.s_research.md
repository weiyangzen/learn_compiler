# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-inval.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-inval.s`
- Purpose: negative AVX-VNNI test with `.arch .noavx512_vnni`, using masked/high-register/ZMM `vpdpbusds` forms that should be rejected.
- Dependencies/integration: validates feature disabling and EVEX-only form rejection together; risk is narrow mnemonic choice, though it is representative.
