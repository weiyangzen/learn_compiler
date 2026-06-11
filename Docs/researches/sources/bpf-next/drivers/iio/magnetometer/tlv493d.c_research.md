# Research: sources/bpf-next/drivers/iio/magnetometer/tlv493d.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/tlv493d.c`
- Purpose/integration: I2C IIO driver for the Infineon TLV493D 3D magnetic sensor with direct reads, triggered-buffer capture, and runtime PM. Exposes X/Y/Z magnetic channels plus temperature.
- Key symbols/config: direct-stream I2C access is central here: the sensor only supports read/write streams from register 0, so the driver maintains a 4-byte write shadow `wr_regs[]`; `tlv493d_set_operating_mode()` edits packed mode bits; `tlv493d_get_measurements()` runtime-resumes the device, polls until `TEMP_CHANNEL` indicates valid data, decodes 12-bit axis/temp samples, and services both sysfs reads and the trigger handler.
- Risks/study notes: study the sensor’s odd bus protocol first; it explains why there is no regmap. Poll timing is derived from `tlv493d_sample_rate_us[]`, so mode changes directly affect timeout behavior. The driver defaults to master-controlled mode, which minimizes power by measuring on demand; if later exposing mode selection, powerdown paths and polling assumptions need re-checking.
