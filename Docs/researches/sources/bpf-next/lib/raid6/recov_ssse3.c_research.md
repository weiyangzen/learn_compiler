# Research: sources/bpf-next/lib/raid6/recov_ssse3.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/recov_ssse3.c`
- Purpose: x86 SSSE3-accelerated RAID-6 recovery backend for two failure modes: two missing data blocks (`raid6_2data_recov_ssse3`) and one missing data plus P parity (`raid6_datap_recov_ssse3`).
- Important symbols: `raid6_has_ssse3()` gates on `XMM`, `XMM2`, and `SSSE3`; `raid6_recov_ssse3` exports the backend with `.name = "ssse3x2"` on x86_64 or `"ssse3x1"` otherwise. Uses GF lookup tables `raid6_vgfmul`, `raid6_gfexi`, `raid6_gfinv`, `raid6_gfexp`.
- Dependencies/config: depends on `<linux/raid/pq.h>` and local `x86.h`; uses `raid6_call.gen_syndrome`, `raid6_get_zero_page()`, and `kernel_fpu_begin/end()`. `CONFIG_X86_64` selects 32-byte dual-lane paths vs 16-byte paths.
- Integration role: plugs into the RAID-6 recovery algorithm table; it reuses the generic syndrome generator to compute deltas, then finishes recovery with SSSE3 `pshufb` table lookups for GF multiplication.
- Risks: heavy inline asm with implicit register protocol and alignment assumptions (`movdqa`), so ABI/compiler constraints matter; pointer table is temporarily rewritten during recovery, so misuse outside expected call pattern would corrupt inputs.
- Study notes: `dp`/`dq` temporarily hold delta-P/delta-Q in the failed data buffers; the core trick is nibble-splitting bytes with `0x0f` masks and using shuffle tables to implement GF multiplies efficiently.
