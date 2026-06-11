# Research: sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/lcd.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/lcd.h`
- Purpose: public LCD interface with config-dependent stubs.
- Important symbols/config: `lcd_disp_at_pos`, `lcd_shiftleft`, `lcd_shiftright`; when `CONFIG_XTFPGA_LCD` is off, these become empty inline functions.
- Integration role: lets board code call LCD helpers unconditionally.
- Study note: stubbed API keeps call sites simple and avoids ifdefs in consumers.
