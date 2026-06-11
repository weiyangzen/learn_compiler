# Research: sources/bpf-next/drivers/media/common/siano/sms-cards.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/siano/sms-cards.c`
- Purpose: board database and board-specific policy hooks for Siano SMS1xxx-family devices.
- Important symbols: `sms_boards[]` maps board IDs to names, firmware names, default modes, GPIO wiring, MTU, crystal, and RC map; `sms_get_board()` exposes lookup; `sms_board_setup()`, `sms_board_power()`, `sms_board_led_feedback()`, and `sms_board_lna_control()` implement board-specific GPIO actions.
- Dependencies: `smscoreapi.h` services like `smscore_get_board_id`, `smscore_configure_gpio`, `smscore_set_gpio`, `smscore_led_state`; RC map names from `smsir.h`.
- Integration role: central policy table used by core/USB/SDIO drivers to choose firmware, defaults, GPIO behavior, and follow-up module loading (`sms_board_load_modules()` requests `smsdvb`).
- Risks: many board events in `sms_board_event()` are no-ops today; GPIO pin `0` is treated as invalid and negative pins mean inverted logic; `BUG_ON` in `sms_get_board()` makes board ID validation non-recoverable.
- Study notes: most interesting behavior is concentrated in Hauppauge variants; generic Siano boards often just contribute identification/default-mode metadata.
