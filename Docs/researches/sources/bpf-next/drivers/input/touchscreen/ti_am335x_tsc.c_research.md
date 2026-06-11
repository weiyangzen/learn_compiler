# Research: sources/bpf-next/drivers/input/touchscreen/ti_am335x_tsc.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/ti_am335x_tsc.c`
- Purpose: TI AM335x TSCADC touchscreen front-end, programming sequencer steps to gather X/Y/Z samples and reporting filtered single-touch coordinates plus pressure.
- Key symbols/config: `titsc_step_config()` lays out sequencer steps dynamically from DT wire configuration/readout count; `titsc_read_coordinates()` averages or trimmed-averages samples; pressure uses the classic 4-wire formula based on `x_plate_resistance`.
- Dependencies/integration: tightly coupled to `ti_am335x_tscadc` MFD/shared ADC block, DT properties (`ti,wires`, `ti,x-plate-resistance`, `ti,coordinate-readouts`, `ti,wire-config`, `ti,charge-delay`), shared IRQ handling, system wake IRQ.
- Risks/study notes: wire mapping is nontrivial and validated against `config_pins`; the code still supports the misspelled legacy property `ti,coordiante-readouts`; pressure computation is skipped if `z1`/`z2` are zero and only values within 12-bit range are reported.
