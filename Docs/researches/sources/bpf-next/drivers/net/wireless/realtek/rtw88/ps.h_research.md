# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/ps.h

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/ps.h`
- Purpose: compact power-save header defining PS thresholds, RPWM bit flags, leave-LPS timing constants, and exported PS APIs.
- Important config:
  - `RTW_LPS_THRESHOLD` is the watchdog traffic threshold used by core logic to decide whether PS should stay active.
  - `POWER_MODE_ACK`, `POWER_MODE_PG`, `POWER_TX_WAKE`, and `POWER_MODE_LCLK` describe RPWM request bits consumed by `rtw_power_mode_change()`.
  - `LEAVE_LPS_TRY_CNT` and `LEAVE_LPS_TIMEOUT` bound firmware leave-LPS wait behavior.
- Dependencies/integration: included by core and bus code; connects `main.c` watchdog/start-stop logic and PCI deep-PS handling to the PS implementation.
- Risks: constants here are protocol-level knobs; changing them alters firmware handshake timing and can surface latent race conditions rather than obvious compile failures.
- Study notes: use this header as the reference for the power-save state machine vocabulary before reading `ps.c`.
