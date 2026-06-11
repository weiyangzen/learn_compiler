# Research: sources/bpf-next/drivers/soc/sophgo/cv1800-rtcsys.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/sophgo/cv1800-rtcsys.c`
- Purpose/integration: Very small MFD parent for the CV1800 RTC subsystem; resolves the named `alarm` IRQ and instantiates one child cell, `"cv1800b-rtc"`.
- Key details/risks: `cv1800_rtcsys_irq_resources[]` is mutated at probe time with the real IRQ, and `devm_mfd_add_devices()` performs the actual child creation. Risk is that this parent adds almost no validation or register handling, so it assumes DT naming/resource layout and child-driver expectations are already correct.
