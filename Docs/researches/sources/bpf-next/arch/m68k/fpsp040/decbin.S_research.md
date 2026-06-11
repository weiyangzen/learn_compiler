# Research: sources/bpf-next/arch/m68k/fpsp040/decbin.S

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/decbin.S`
Inverse of `bindec`: converts normalized packed BCD from `ETEMP(a6)` into exact extended-precision value in `fp0`. Main stages are exponent decode (`calc_e`), mantissa accumulation (`calc_m`), append/strip-zero normalization (`ap_st_z`/`ap_st_n`), power-of-ten synthesis with directed rounding (`pwrten`), and final multiply/divide (`norm`); it depends on `PTENRN/RM/RP` tables and FPSP frame macros. Integration is FPSP decimal input parsing; risks are again rounding-table complexity and strong coupling to packed-decimal representation details.
