# Research: sources/bpf-next/drivers/ptp/ptp_clockmatrix.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_clockmatrix.c`
Purpose: full PHC driver for Renesas/IDT ClockMatrix timing devices, including firmware loading, multi-ToD/multi-PLL channel bring-up, time/frequency/phase adjustment, per-output sync, and EXTS polling.

Important symbols/configuration: module param `firmware`; per-channel `struct idtcm_channel`; firmware-version abstraction via `IDTCM_FW_REG()`/`fw_ver`; two capability tables (`idtcm_caps` and `_deprecated`) select newer vs older settime/adjtime semantics; `tod_mask`, per-channel `pll`, and `output_mask` are firmware-driven configuration knobs.

Dependencies: depends on MFD `rsmu` regmap/lock, register definitions from `idt8a340_reg.h`, PTP core, firmware loader, delayed work, and `ptp_private.h` helpers like `ptp_find_pin()`.

Integration role: registers up to `MAX_TOD` independent PHCs, with non-PHC ToD channels still used for EXTS capture. It sits atop the common PTP core and exposes hardware-specific `adjfine/adjtime/adjphase/enable/do_aux_work`.

Risks: very stateful driver with firmware-version branches, delayed EXTS polling, and multiple hardware programming modes; firmware contents can override masks and PLL routing; `idtcm_load_firmware()` treats some parsed addresses as driver-side metadata and writes others directly, so malformed firmware is a significant trust boundary.

Study notes: start with `idtcm_probe()`, `set_default_masks()`, and `idtcm_enable_channel()`. Then study one time path (`idtcm_gettime`/`settime`/`adjtime`) and one event path (`idtcm_extts_enable` -> `idtcm_extts_check`).
