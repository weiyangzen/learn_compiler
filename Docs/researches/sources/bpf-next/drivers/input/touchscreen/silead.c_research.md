# Research: sources/bpf-next/drivers/input/touchscreen/silead.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/silead.c`
- Purpose: Silead I2C touchscreen driver with firmware upload, optional pen support, ACPI/DT quirks, and resume-time recovery.
- Key symbols/config: `silead_ts_setup()` sequences reset/init/load/startup; firmware name comes from ACPI/ID or `firmware-name`; `silead_ts_load_fw()` optionally falls back to EFI-embedded firmware and applies `silead,efi-fw-min-max`.
- Dependencies/integration: depends on regulators `vddio`/`avdd`, optional power GPIO, firmware loader/platform fallback, ACPI + OF matching, MT slots, optional pen input device.
- Risks/study notes: firmware is mandatory for normal operation and calibration differs between filesystem and EFI copies; pen support is explicitly disabled for EFI fallback; `silead_ts_request_pen_input_dev()` appears to set `data->input->id.bustype` instead of `pen_input->id.bustype`, which is a visible bug candidate.
