# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/bmi.c

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/bmi.c`
- Purpose: implementation of the Bootloader Messaging Interface used before firmware handoff.
- Important symbols: `ath6kl_bmi_done()` closes the BMI window; `ath6kl_bmi_get_target_info()` handles old/new target-info formats using `TARGET_VERSION_SENTINAL`; memory/register accessors `ath6kl_bmi_read/write/reg_read/reg_write`; execution helpers `ath6kl_bmi_execute()`, `ath6kl_bmi_set_app_start()`; compressed-download helpers `ath6kl_bmi_lz_stream_start()`, `ath6kl_bmi_lz_data()`, `ath6kl_bmi_fast_download()`.
- Dependencies: `core.h`, `hif-ops.h`, `target.h`, `debug.h`, and HIF BMI transport methods `ath6kl_hif_bmi_write/read`.
- Integration role: boot-time control plane between host and target ROM/bootloader. `ath6kl_core_init()` uses it before WMI exists to identify the chip and download firmware.
- Risks: all commands are forbidden after `done_sent`; chunk sizing/alignment is manual. `ath6kl_bmi_write()` mutates `len_remain` when padding unaligned tails, which is subtle but intentional. USB and non-USB target-info read paths differ.
- Study notes: almost every function builds a command packet in `ar->bmi.cmd_buf`, writes it through HIF, and optionally reads a response. Understanding `max_data_size` vs `max_cmd_size` is key.
