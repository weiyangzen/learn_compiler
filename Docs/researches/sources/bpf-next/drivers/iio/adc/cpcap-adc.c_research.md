# Research: sources/bpf-next/drivers/iio/adc/cpcap-adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/cpcap-adc.c`
Purpose: Motorola CPCAP PMIC ADC driver exposing raw and processed readings for battery, USB, thermals, and current-sense channels, including hardware calibration and per-board timing profiles.

Important symbols/configuration:
- `struct cpcap_adc_ato` holds undocumented timing fields used to program `ADCC1/ADCC2`; board compatibility data selects one profile.
- `bank_phasing[]` and mutable `bank_conversion[]` implement per-channel alignment, scaling, and calibration offsets.
- `cpcap_adc_calibrate()` calibrates `CHG_ISENSE` and `BATTI` using ADC calibration registers and thresholds, with vendor-specific behavior (`ST` vs `TI`).
- Processed temperature for `AD0`/`AD3` uses `temp_map[]`, except ST die temp on `AD3` uses a special formula.

Dependencies and integration:
- Regmap comes from parent CPCAP MFD; vendor is queried with `cpcap_get_vendor()`.
- Uses a named threaded IRQ `"adcdone"` and a waitqueue for completion.
- IIO direct mode and software buffer mode are declared, but the visible file only implements direct reads.

Risks:
- Timing/control semantics are poorly documented in-code; many bitfields are annotated as “please document when using these.”
- Calibration mutates global `bank_conversion[]`, so the driver assumes a single device instance or uniform calibration semantics per module load.
- Processed values depend on phasing, calibration, vendor, and board ATO profile; regressions are easy if any table entry changes.
- Several module metadata strings are malformed in the visible snippet (missing quote in author), so the file merits syntax-level verification.

Study notes:
- This is a table-driven driver with a lot of board and vendor policy encoded in data, not just mechanics.
- Start with `cpcap_adc_read()`, then follow `cpcap_adc_start_bank()`, `cpcap_adc_read_bank_scaled()`, `cpcap_adc_phase()`, and `cpcap_adc_convert()`.
