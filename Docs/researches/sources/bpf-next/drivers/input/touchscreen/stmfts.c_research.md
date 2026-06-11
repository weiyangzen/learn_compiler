# Research: sources/bpf-next/drivers/input/touchscreen/stmfts.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/stmfts.c`
- Purpose: STMicroelectronics FTS I2C touchscreen driver with multitouch, hover, touchkeys, LED regulator support, sysfs status/config inspection, and runtime/system PM.
- Key symbols/config: `stmfts_parse_events()` dispatches 8-byte event records; `stmfts_command()` waits on `cmd_done` completion triggered by controller-ready/status events; `hover_enable` sysfs toggles hover sensing live.
- Dependencies/integration: regulators `vdd`/`avdd`, optional `ledvdd`, threaded IRQ requested `NO_AUTOEN`, runtime PM, LED class device, OF match `"st,stmfts"`, MT input.
- Risks/study notes: event handlers sync per event instead of per whole frame; power-on assumes IRQ delivery is functional before command completions can resolve; hover/key features are optional and guarded by runtime state plus mutex.
