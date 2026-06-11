# Research: sources/bpf-next/drivers/hid/bpf/progs/IOGEAR__Kaliber-MMOmentum.bpf.c

Source group: `group-001853-af0bf2998dd6`
Grouped report: `Docs/researches/groups/group-001853-af0bf2998dd6_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/IOGEAR__Kaliber-MMOmentum.bpf.c`
- Purpose: simple descriptor-only fix for an IOGEAR MMO mouse whose extra 7 buttons are marked constant and therefore ignored by the kernel.
- Important symbols/config: shared vendor ID `0x258A`, PID `0x0027`, and hardcoded descriptor offsets `{84, 112, 140}`.
- Dependencies: only `hid_bpf`/helper headers; no event rewriting, only `HID_BPF_RDESC_FIXUP`.
- Integration role: `hid_fix_rdesc` verifies the device appears to be the keyboard interface (`data[3] == 0x06`) and flips `Input (Cnst,Var,Abs)` to `Input (Data,Var,Abs)` at the known offsets; `probe` restricts binding to descriptor size `213`.
- Risks: exact byte offsets are firmware-specific; the “keyboard interface” check is shallow and only inspects one descriptor byte; no guard confirms all three target offsets still match expected surrounding structure.
- Study notes: this is one of the smallest fixups in the set and demonstrates the common pattern of patching only individual descriptor bytes instead of replacing the full descriptor.
