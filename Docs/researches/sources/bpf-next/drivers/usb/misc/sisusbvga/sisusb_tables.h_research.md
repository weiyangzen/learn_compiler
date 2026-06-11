# Research: sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb_tables.h

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb_tables.h`
- Purpose: large static data-table blob used by sisusb mode initialization and VGA register programming.
- Important symbols/config: palette tables (`SiS_MDA_DAC`, `SiS_CGA_DAC`, `SiS_EGA_DAC`, `SiS_VGA_DAC`), mode descriptor tables (`SiSUSB_SModeIDTable`, `SiSUSB_EModeIDTable`, `SiSUSB_RefIndex`, `SiSUSB_ModeResInfo`), standard register tables (`SiSUSB_StandTable`, `SiSUSB_CRT1Table`), and clock tables (`SiSUSB_VCLKData`).
- Dependencies: type definitions from `sisusb_struct.h`; SiS resolution identifiers such as `SIS_RI_640x480` are referenced here and must come from other sisusb sources not shown.
- Integration role: this header is the hardware knowledge base for mapping abstract display modes to exact CRT/VCLK/register sequences.
- Risks: the tables are opaque and magic-number heavy, so review/debug work is difficult without datasheets or the applying code; several entries are marked temporary/fake in comments, which signals quirk-driven behavior rather than clean derivation.
- Study notes: because this file is data-only, useful study paths are tracing how a mode ID indexes `SiSUSB_EModeIDTable` and `SiSUSB_RefIndex`, then how the chosen CRT/VCLK tables are written by the implementation.
