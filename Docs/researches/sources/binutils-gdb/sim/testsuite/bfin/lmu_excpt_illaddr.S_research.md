# Research: sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_illaddr.S

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lmu_excpt_illaddr.S`
Illegal-address exception suite for LMU/MMR decoding: it defines SRAM base/size constants, programs CPLBs for SRAM, the self-check region, and MMR space, enables `ENDCPLB`, then in supervisor mode probes illegal core MMR addresses (`addr[19:16] != 0`), illegal peripheral windows, and illegal offsets inside peripherals. The central symbols are the `SR_*`/`*_SRAM_*` configuration macros, `int15`, `handler`, and the `X01..X28` cases; on fault the handler logs `SEQSTAT`, `DCPLB_FAULT_ADDR`, `RETX`, then rewrites `P1` from safe `P2` so the retried store completes. Integration role is LMU address-decoder validation rather than generic memory protection, and the big study note is that it is supervisor-only, store-only, and intentionally depends on exception restart to escape each bad access.
