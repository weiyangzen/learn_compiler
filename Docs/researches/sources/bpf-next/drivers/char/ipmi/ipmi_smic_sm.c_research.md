# Research: sources/bpf-next/drivers/char/ipmi/ipmi_smic_sm.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_smic_sm.c`
- Purpose: concrete SMIC state-machine implementation for the SI core.
- Important symbols/config: `smic_debug` module param controls logging; `enum smic_states` models write/read/error phases; buffer sizes are capped at 80 bytes; retry budget is `SMIC_MAX_ERROR_RETRIES`, timeout is `SMIC_RETRY_TIMEOUT`.
- Core logic: `start_smic_transaction()` validates request size and initializes write/read cursors; `smic_event()` drives the protocol by reading flags/status, emitting SMIC control codes, transferring bytes, handling timeouts, and returning `enum si_sm_result`.
- Dependencies/integration: uses `struct si_sm_io` byte accessors from the transport backend and exports `const struct si_sm_handlers smic_smi_handlers`.
- Risks/study notes: error recovery restarts from the original request until retry budget is exhausted, then moves to `SMIC_HOSED`. `smic_detect()` only rejects the obvious bogus-address case (`flags == 0xff`), so detection is intentionally shallow.
