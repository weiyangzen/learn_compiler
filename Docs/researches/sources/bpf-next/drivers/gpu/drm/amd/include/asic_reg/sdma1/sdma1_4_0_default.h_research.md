# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_default.h

Source group: `group-001532-3ab43fbb3f1c`
Grouped report: `Docs/researches/groups/group-001532-3ab43fbb3f1c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_default.h`
- Purpose: defines reset/default values for the SDMA1 v4.0 register block. It is data-only: every symbol is `mmSDMA1_*_DEFAULT`, with no logic.
- Important symbols/configuration: defaults cover global control (`POWER_CNTL`, `CLK_CTRL`, `CNTL`, `CHICKEN_BITS`, `GB_ADDR_CONFIG`), translation/cache state (`UTCL1_*`), diagnostics (`STATUS*`, `ERROR_LOG`, `PERFMON_CNTL`), and per-engine queue state for `GFX`, `PAGE`, `RLC0`, and `RLC1`.
- Notable visible defaults: `mmSDMA1_CNTL_DEFAULT` is `0x2` (only the bit matching `UTC_L1_ENABLE` is set in the visible mask file); ring and IB base/rptr/wptr registers default to zero; `*_RB_CNTL_DEFAULT` values leave rings effectively unconfigured at reset; `VERSION_DEFAULT` is `0x00000400`; `ID_DEFAULT` is `0x1`.
- Dependencies/integration role: paired with the matching offset and shift/mask headers, this gives software enough information to compare hardware state against reset state, initialize queues, and validate expected power/VM/cache configuration for SDMA1 v4.0.
- Risks: these constants are revision-specific and numerous; using them with the wrong offset map or wrong ASIC stepping would silently program incorrect hardware state. Many defaults are nonzero control bitfields, so treating “reset” as “all zeros” would be wrong.
- Study notes: the repeated `GFX`/`PAGE`/`RLC0`/`RLC1` patterns show four queue-context families with near-identical register sets; compare their defaults when tracing context-switch or ring bring-up logic elsewhere.
