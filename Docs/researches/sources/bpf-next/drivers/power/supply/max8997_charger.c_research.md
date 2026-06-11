# Research: sources/bpf-next/drivers/power/supply/max8997_charger.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max8997_charger.c`
Purpose: charger consumer/control driver for MAX8997/MAX8966 that mainly exposes battery status/presence/online and drives a regulator named `"charger"` based on MUIC/extcon cable events. `struct charger_data` ties together the MFD device, a `power_supply`, optional current-limited regulator, extcon device `"max8997-muic"`, and a work item; register reads of `STATUS4` back the power-supply properties. Probe also programs end-of-charge current and timeout fields from platform data before registering the supply. Integration role is narrow but important: it bridges MUIC cable classification to regulator current limit and charger enable.

Risks/study notes: the driver mutates `pdev->dev.of_node` temporarily to fetch the regulator from the parent node, which is a subtle integration hack and worth remembering when tracing resources. Extcon handling assumes named states map directly to fixed current limits; there is no richer negotiation or event-specific error recovery.
