# Research: sources/bpf-next/arch/alpha/include/asm/console.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/console.h`
- Purpose: declarations for Alpha SRM/console callback interface.
- Important symbols/config: callback APIs (`callback_puts/getc/open/read/getenv/setenv/save_env`), `srm_fixup`, `srm_puts`, `srm_printk`, `callback_init_done`, `callback_init`.
- Dependencies: includes `<uapi/asm/console.h>` and forward-declares HWRPB/CRB structures.
- Integration role: primary firmware ABI surface consumed by bootloaders and likely early platform code.
- Risks: callback signatures are firmware ABI, so buffer sizes, units, and calling conventions must remain exact.
- Study notes: this header is the key link between Alpha boot C code and SRM firmware services.
