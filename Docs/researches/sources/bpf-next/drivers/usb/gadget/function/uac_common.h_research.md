# Research: sources/bpf-next/drivers/usb/gadget/function/uac_common.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uac_common.h`
- Purpose: tiny shared UAC constant header.
- Key symbols: `UAC_MAX_RATES` is set to `10`.
- Dependencies: none beyond inclusion.
- Integration role: provides a common fixed-size bound for sample-rate arrays in UAC1/UAC2/generic audio structs.
- Risks: any code assuming more than 10 discrete rates will truncate elsewhere.
- Study notes: this constant is the only cross-version shared parameter visible in the prompt.
