# Research: sources/bpf-next/drivers/hid/bpf/progs/Logitech__SpaceNavigator.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Logitech__SpaceNavigator.bpf.c`
- Purpose: corrects SpaceNavigator descriptors that incorrectly mark 6-axis translation/rotation inputs as relative instead of absolute.
- Important symbols/config: Logitech VID/PID, known descriptor sizes `202/217/228`, and patch offsets `{32, 36, 49, 53}` covering multiple firmware variants.
- Dependencies: descriptor-only fix using `hid_bpf` helpers; comments reference a prior kernel attempt with incorrect offsets.
- Integration role: `hid_fix_rdesc` scans all known input-item offsets and converts `0x81 0x06` to `0x81 0x02`; `probe` accepts only known descriptor sizes and rejects already-fixed descriptors by checking both old and newer offset pairs.
- Risks: the code deliberately applies all known offsets regardless of descriptor size, which is tolerant but broad; unknown firmware layouts remain unsupported; there is no deeper structural validation beyond size and current bytes.
- Study notes: this file is notable for explicitly handling multiple hardware generations and for using probe-time “kernel already fixed?” detection to avoid double-patching.
