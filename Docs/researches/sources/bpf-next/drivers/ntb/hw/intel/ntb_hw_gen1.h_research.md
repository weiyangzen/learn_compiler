# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen1.h

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen1.h`
Gen1/Xeon register map, errata flags, constants, and shared function declarations for the Intel NTB driver stack.

- Defines all key Gen1 MMIO/config offsets: translation bases/limits, secondary BARs, PPD/topology byte, doorbells, scratchpads, error/status registers, and B2B-specific windows.
- Encodes Gen1 topology interpretation via `XEON_PPD_*` masks and values for PRI/SEC/B2B USD/DSD modes plus split-BAR detection.
- Resource shape constants matter: `XEON_MW_COUNT=2`, `HSX_SPLIT_BAR_MW_COUNT=3`, `XEON_DB_COUNT=15`, `XEON_DB_MSIX_VECTOR_COUNT=4`, `XEON_SPAD_COUNT=16`, and the fixed B2B peer-config window size `XEON_B2B_MIN_SIZE=0x8000`.
- Errata flags declared here (`NTB_HWERR_SDOORBELL_LOCKUP`, `NTB_HWERR_SB01BASE_LOCKUP`, `NTB_HWERR_B2BDOORBELL_BIT14`, `NTB_HWERR_MSIX_VECTOR32_BAD`, `NTB_HWERR_BAR_ALIGN`, `NTB_HWERR_LTR_BAD`) drive runtime workarounds across all Intel generations.
- Declares shared helpers and NTB callbacks implemented mostly in `ntb_hw_gen1.c`, including interrupt setup, MW mapping helpers, DB/SPAD accessors, and link functions.
- Integration role: this header is the bridge between the common Intel core and generation-specific files; both Gen3 and Gen4 include it for reused errata constants and helper prototypes.
- Study note: despite the name, the errata namespace extends beyond Gen1 and is reused for later-generation quirks.
