# Research: sources/bpf-next/drivers/macintosh/windfarm_ad7417_sensor.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_ad7417_sensor.c`
Purpose: Windfarm sensor driver for AD7417 temperature/ADC chips on supported PowerMac/Xserve systems.

Important symbols/configuration: per-chip `struct wf_ad7417_priv`; sensor getters `wf_ad7417_temp_get()` and `wf_ad7417_adc_get()`; ADC scaling constants; chip init `wf_ad7417_init_chip()`; registration helper `wf_ad7417_add_sensor()`.

Dependencies: I2C, OF `hwsensor-location`, Windfarm core (`windfarm.h`), MPU calibration data from `windfarm_mpu.h`.

Integration role: binds to AD7417 I2C devices on PowerMac7,2/7,3/RackMac3,1, determines CPU A vs B from location strings, fetches MPU calibration, then registers five Windfarm sensors: ambient temp, diode temp, 12V current, CPU voltage, CPU current.

Risks: repeated I2C retry loop returns generic `-1` on failure rather than richer errno; location parsing is string-prefix based; fixed sensor naming is hard-coded because DT child nodes are not used.

Study notes: temperature reads are direct 8.8 fixed-point; ADC channel 1 conversion uses MPU diode calibration coefficients, while channels 2-4 use fixed scales from Apple/Darwin data.
