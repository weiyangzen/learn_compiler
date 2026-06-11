# Research: sources/bpf-next/drivers/hid/bpf/progs/Trust__Philips-SPK6327.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Trust__Philips-SPK6327.bpf.c`
- Purpose: fixes a keyboard whose modifier byte is declared as an array, causing all modifiers to collapse to left shift behavior.
- Important symbols/config: Trust VID/PID, interface size check `169`, and patch byte `data[101]`.
- Dependencies: descriptor-only.
- Integration role: `hid_fix_rdesc` changes `Input Array` to `Input Variable` by rewriting `0x00 -> 0x02` at byte 101; `probe` applies only to the 169-byte interface and excludes the 62-byte companion interface.
- Risks: patch has no additional structure validation beyond descriptor size; byte offset is interface-version-specific.
- Study notes: the file is intentionally minimal and documents the exact user-visible symptom rather than reproducing the full descriptor.
