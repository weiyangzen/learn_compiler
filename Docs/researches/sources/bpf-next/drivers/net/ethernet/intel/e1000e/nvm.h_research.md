# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/nvm.h

Source group: `group-002482-1b4fd8351a3d`
Grouped report: `Docs/researches/groups/group-002482-1b4fd8351a3d_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/nvm.h`
- Purpose: small header exposing NVM-related public prototypes and one opcode constant to the rest of the driver.
- Important symbols/configuration:
  - Declares acquire/release, EERD polling, generic MAC/PBA readers, checksum helpers, SPI write helper, and `e1000e_valid_led_default`.
  - `#define E1000_STM_OPCODE 0xDB00`.
- Dependencies:
  - Depends on `struct e1000_hw` and driver scalar typedefs from included driver headers.
- Integration role:
  - Serves as the contract for NVM support shared across chip-specific code and core driver code.
- Risks:
  - Header is intentionally thin; behavior and bounds are entirely in `nvm.c`/other implementation files.
  - One declared symbol, `e1000e_valid_led_default`, is not implemented in the provided subset, so its behavior cannot be assessed here.
- Study notes:
  - Use this file as the surface map of NVM services, then jump into `nvm.c` for actual protocol details.
