# Research: sources/bpf-next/drivers/input/misc/pm8941-pwrkey.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/pm8941-pwrkey.c`
- Purpose: Qualcomm PMIC power-key/resin driver family, supporting multiple PON generations, optional debounce/pull-up programming, reboot-time PS_HOLD reset-type configuration, and software debounce.
- Important symbols/config: Variant descriptor `struct pm8941_data`, runtime state `struct pm8941_pwrkey`, reboot notifier `pm8941_reboot_notify()`, software debounce init from `PON_DBC_CTL`, and OF match table binding compatible strings to variant data.
- Dependencies: Parent regmap, platform/OF address discovery, reboot notifier, input core, PM sleep ops.
- Integration role: `probe()` locates the correct regmap/base address, reads PMIC revision/subtype, optionally programs hardware debounce and pull-up, computes a software debounce window from hardware settings, requests the IRQ, registers input, and optionally registers a reboot notifier to choose shutdown/warm/hard reset PS_HOLD behavior.
- Risks: This driver mixes several generations with subtly different register semantics; `subtype`, `revision`, and optional `pon_pbs_baseaddr` all matter. IRQ handler simulates a press if it sees a release without prior press, which is pragmatic but hides ordering issues from callers.
- Study notes: Read this as a generic framework parameterized by `pm8941_data`. The interesting part is the interaction between hardware debounce, inferred software debounce, and reboot-time PON reset configuration.
