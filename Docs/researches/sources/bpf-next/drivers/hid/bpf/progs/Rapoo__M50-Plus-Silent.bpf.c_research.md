# Research: sources/bpf-next/drivers/hid/bpf/progs/Rapoo__M50-Plus-Silent.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Rapoo__M50-Plus-Silent.bpf.c`
- Purpose: enables two side buttons on the Rapoo M50 by widening the mouse button usage range from 3 to 5.
- Important symbols/config: `VID_RAPOO`, `PID_M50`, `RDESC_SIZE 186`, and patch byte `data[17]`.
- Dependencies: descriptor-only; uses only core HID-BPF helpers.
- Integration role: `hid_rdesc_fixup_rapoo_m50` flips the button `Usage Maximum` byte from `0x03` to `0x05`; `probe` binds only to the 186-byte descriptor.
- Risks: single-byte blind patch with no structural guard beyond total descriptor length; if another interface shares the same size but different layout, the patch would be unsafe.
- Study notes: the report already allocates 5 button bits, so the descriptor bug is only the exposed usage range, making this a minimal but high-impact fix.
