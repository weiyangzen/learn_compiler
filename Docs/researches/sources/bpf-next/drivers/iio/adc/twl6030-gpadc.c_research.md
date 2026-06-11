# Research: sources/bpf-next/drivers/iio/adc/twl6030-gpadc.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/twl6030-gpadc.c`
- Purpose: platform IIO driver for TWL6030/TWL6032 GPADC blocks, focused on calibrated processed readings using factory trim data.
- Important symbols/config: `twl6030_gpadc_platform_data` abstracts TWL6030 vs TWL6032 differences in channel tables, conversion trigger register, result register mapping, and calibration routine; `twl6030_ideal[]`/`twl6032_ideal[]` plus `twl6030_chnl_calib` encode two-point calibration metadata.
- Data/control flow: probe allocates per-channel calibration storage, runs the chip-specific trim decoding/calibration pass, requests IRQ, enables GPADC hardware and input routing, then exposes direct-mode IIO channels; each read starts a conversion, waits on a completion signaled by IRQ, then returns raw corrected code or processed millivolts.
- Dependencies/integration: uses TWL I2C helpers, platform IRQ, device-match data for TWL6030 vs TWL6032, and PM hooks that toggle the GPADC module through `TOGGLE1`; input routing is explicitly configured through USB and MISC registers.
- Risks: the read path waits up to 5 seconds for completion, so IRQ misconfiguration becomes very visible; some channels intentionally expose only raw because no conversion formula is defined; calibration logic is dense and chip-specific, especially the TWL6032 trim bitfield reconstruction.
- Study notes: the main research value is the calibration pipeline: trim-register decoding -> per-channel gain/offset error estimation -> corrected raw code -> processed voltage/current-like value.
