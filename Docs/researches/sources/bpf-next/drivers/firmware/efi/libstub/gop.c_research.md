# Research: sources/bpf-next/drivers/firmware/efi/libstub/gop.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/gop.c`
- Purpose: parse `video=efifb:` options, pick/set a GOP mode, and export framebuffer + EDID info into kernel screen structures.
- Important symbols/config: parser state `cmdline`, option parsers for `mode=`, `WxH[-fmt/depth]`, `auto`, `list`; mode selectors `choose_mode_*`; `efi_setup_graphics()`.
- Dependencies: GOP, EDID active/discovered protocols, console input wait helper, screen/EDID structs, EFI text output.
- Integration role: common graphics initialization path for stubs that want early framebuffer setup or mode changes before handoff.
- Risks/study notes: mode listing is interactive and waits for a key/timer; primary GOP selection prefers handles exposing `EFI_CONSOLE_OUT_DEVICE_GUID`; invalid pixel formats are rejected early to avoid unusable framebuffers.
