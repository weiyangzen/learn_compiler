# Research: sources/bpf-next/drivers/input/joystick/tmdc.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/joystick/tmdc.c`
- Purpose: gameport/input driver for ThrustMaster DirectConnect/BSP devices, supporting up to two ports on one gameport.
- Important symbols: `struct tmdc_model` is the model/capability table; `tmdc_read_packet()` samples both logical ports in one timing loop; `tmdc_setup_port()` builds per-port `input_dev`s from model data.
- Configuration/protocol: uses fixed byte positions (`tmdc_byte_a`, `tmdc_byte_d`) and model-dependent axis/button tables (`tmdc_abs*`, `tmdc_btn_*`). Device identity comes from `TMDC_BYTE_ID` and packet definition bytes.
- Dependencies/integration: raw `gameport` access plus polled input devices; `tmdc_connect()` probes and conditionally instantiates port 0/1.
- Risks: parser and model logic are table-heavy and sensitive to bad definitions. Two visible code smells: `tmdc_parse_packet()` returns early when an axis entry is `< 0`, which can skip later hats/buttons for `TMDC_MODE_AT`; `tmdc_setup_port()` formats `phys` with loop variable `i` rather than `idx`, so the path suffix looks suspicious.
- Study notes: start with `tmdc_models[]`, then read `tmdc_setup_port()` and `tmdc_parse_packet()` together; that is where the abstract model description becomes concrete input capabilities and runtime decoding.
