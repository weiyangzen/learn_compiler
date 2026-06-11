# Research: sources/bpf-next/drivers/net/phy/as21xxx.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/as21xxx.c`
- Purpose: Aeonsemi AS21xxx driver with unusual firmware-first identification, IPC command transport, firmware version reporting, PTP clock enable, rate-adaptation enable, custom link-status decoding, and LED control.
- Important symbols: generic pre-firmware ID `PHY_ID_AS21XXX`, firmware boot path (`aeon_firmware_load()/boot()`), IPC protocol (`VEND1_IPC_*`, parity synchronization, `aeon_ipc_send_msg()`), and `as21xxx_match_phy_device()` which can load firmware during driver matching to obtain the final model ID.
- Dependencies/integration: uses phylib C45 access, firmware loader via DT `firmware-name`, mutex-protected IPC state in `as21xxx_priv`, and phylib LED hooks. The first `phy_driver` entry exists only to catch the generic ID and trigger firmware loading.
- Risks/study notes: matching depends on probe order and on side effects inside `match_phy_device()`, which is unusual and fragile. There are visible edge cases worth checking: LED index guards use `index > AEON_MAX_LEDS` even though valid indices are `0..4`, and forced-speed decoding masks with `VEND1_SPEED_STATUS` instead of the narrower `VEND1_SPEED_MASK`.
