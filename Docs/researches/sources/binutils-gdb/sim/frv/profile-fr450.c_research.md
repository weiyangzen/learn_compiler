# Research: sources/binutils-gdb/sim/frv/profile-fr450.c

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr450.c`
- Purpose: FR450-specific timing model, mostly implemented as targeted overrides atop FR400/FR500 behavior.
- Important symbols/config: exported handlers are `frvbf_model_fr450_u_*`; most forward directly to FR400 or FR500 implementations, while a smaller set overrides latencies for `imul`, `idiv`, `gr_load`, `fr2gr`, and FR450-only media op `u_media_4_mclracca`.
- Dependencies/integration: includes `profile-fr400.h` and reuses FR400/FR500 model functions rather than maintaining a fully separate state machine.
- Integration role: acts as a thin compatibility layer mapping FR450 architectural timing differences onto shared machinery.
- Risks: two visible delegations look suspicious on their face: `frvbf_model_fr450_u_gr_load` pass 1 calls `frvbf_model_fr500_u_fr_load`, and `frvbf_model_fr450_u_fr_store` delegates to `frvbf_model_fr400_u_fr_load`; both names/comments suggest likely copy/paste mistakes unless the ABI is intentionally compatible. This file should be reviewed against generated instruction signatures or historical behavior.
- Study notes: start with the few non-forwarding functions; they define the actual FR450 deltas and explain why most of the file can reuse FR400/FR500 code.
