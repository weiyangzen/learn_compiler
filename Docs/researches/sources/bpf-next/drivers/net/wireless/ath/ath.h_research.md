# Research: sources/bpf-next/drivers/net/wireless/ath/ath.h

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath.h`
- Purpose: shared Atheros common-layer header used across multiple ath drivers.
- Important symbols/config: defines common device state (`struct ath_common`), register access abstraction (`struct ath_ops`), power-save hooks (`struct ath_ps_ops`), regulatory model, crypt capabilities/key layout, ANI/cycle counters, bus types, and the `ATH_DEBUG` bitmask taxonomy. Logging wrappers (`ath_err`, `ath_dbg`, etc.) are also here.
- Dependencies/integration: this is the interface built by `ath.o` from the top-level Makefile. Subdrivers select `ATH_COMMON` and then share common regulatory, key-cache, and debug infrastructure through these declarations.
- Risks/study notes: many APIs are only declared here, not implemented in the provided subset. `ath_dbg` compiles to a no-op stub when `CONFIG_ATH_DEBUG` is off, so code may rely on debug-only assertions/logging disappearing in production.
