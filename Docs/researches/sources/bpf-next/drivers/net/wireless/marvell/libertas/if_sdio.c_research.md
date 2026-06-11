# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/if_sdio.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_sdio.c`
- Purpose: SDIO transport implementation for Libertas, covering probe/remove, power-on/off, firmware download, interrupt handling, and packet movement between firmware and the core driver.
- Key symbols: `if_sdio_card`, `if_sdio_packet`, `fw_table`, `if_sdio_card_to_host()`, `if_sdio_host_to_card()`, `if_sdio_prog_helper()`, `if_sdio_prog_real()`, `if_sdio_finish_power_on()`, suspend/resume hooks, and `user_rmmod` for SD8688 shutdown behavior.
- Dependencies/integration: depends on Linux SDIO/MMC/PM APIs and `host.h`/`if_sdio.h`; binds transport callbacks into `struct lbs_private` (`hw_host_to_card`, deep-sleep hooks, reset, power save/restore) and feeds RX/events/command responses to `lbs_process_rxed_packet()`, `lbs_queue_event()`, and `lbs_notify_command_response()`.
- Risks/study notes: code is timing- and controller-sensitive, with repeated comments that transfers must occur in a single transaction and often be block-aligned; firmware-presence detection for 8686 is heuristic rather than exact; async firmware loading finishes in a callback; `wait_event(card->pwron_waitq, priv->fw_ready)` assumes `fw_ready` will eventually flip; reset/remove paths are concurrency-heavy.
