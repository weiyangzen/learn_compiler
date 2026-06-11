# Research: sources/bpf-next/drivers/hid/bpf/progs/Mistel__MD770.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Mistel__MD770.bpf.c`
- Purpose: fixes the MD770 NKRO interface so additional simultaneous keys are reported as variables instead of an array, allowing the second interface to function.
- Important symbols/config: `VID_HOLTEK`, `PID_MD770`, `RDESC_SIZE 203`, and the single-byte patch target `data[201]`.
- Dependencies: descriptor-only fix; no helper macros beyond the base HID-BPF headers.
- Integration role: `hid_rdesc_fixup_mistel_md770` changes the second byte of the final `Input` item from `0x00` to `0x02` when present; `probe` binds only to the 203-byte descriptor.
- Risks: the fix assumes the malformed item remains at byte 200/201; no validation of surrounding descriptor contents is performed, so a different 203-byte descriptor variant could be patched incorrectly.
- Study notes: comments include the full original report descriptor and point directly at the NKRO report’s broken `Input (Data,Arr,Abs)` declaration.
