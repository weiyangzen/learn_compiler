# Research: sources/bpf-next/lib/reed_solomon/encode_rs.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/reed_solomon/encode_rs.c`
- Purpose: generic included-body Reed-Solomon parity generator shared by 8-bit and 16-bit wrappers.
- Important symbols/logic: computes feedback term `fb` from input symbol XOR leading parity, updates parity shift register using `genpoly`, then shifts `par[]`.
- Dependencies: relies on wrapper-supplied locals (`rsc`, `data`, `len`, `par`, `invmsk`), codec tables `index_of`, `alpha_to`, `genpoly`, and `rs_modnn()`.
- Integration role: core encoder engine included into `encode_rs8()` and `encode_rs16()`.
- Risks: caller must zero-init `par[]` before use; invalid `len` relative to code parameters returns `-ERANGE`.
- Study notes: parity buffer is updated in place and stored as `uint16_t` symbols even for 8-bit payload APIs so larger symbol sizes remain representable.
