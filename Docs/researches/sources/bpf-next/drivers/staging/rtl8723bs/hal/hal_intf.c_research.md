# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_intf.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/hal_intf.c`
Thin dispatch layer from generic driver entry points to RTL8723B/SDIO-specific implementations. It wires init/deinit, DM init/watchdog, xmit/recv setup, BB/RF register access, channel changes, interrupt control, H2C/C2H helpers, and management-frame transmit behavior. Important symbols are `rtw_hal_init`, `rtw_hal_deinit`, `rtw_hal_mgnt_xmit`, `rtw_hal_update_ra_mask`, `rtw_hal_read_bbreg`/`write_bbreg`, `rtw_hal_read_rfreg`/`write_rfreg`, and `rtw_hal_fill_h2c_cmd`. Dependencies are the chip-specific `rtl8723b*`/`rtl8723bs*` entry points plus shared helpers from `hal_com.c`. Integration role: central abstraction boundary between core `rtw_*` logic and chip-family code. Risks/study notes: almost all semantics live in downstream chip-specific functions; the only substantial local policy is mgmt-frame BIP/AES handling and post-init sequencing.
