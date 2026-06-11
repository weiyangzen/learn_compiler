# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_register.h

Source group: `group-002489-2ab8b0182385`
Grouped report: `Docs/researches/groups/group-002489-2ab8b0182385_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_register.h`
- Purpose: provides the MMIO register map and bitfield definitions for i40e hardware, using `SHIFT`/`MASK` macros and indexed-address macros to encode the device’s register ABI.
- Important symbols: `I40E_MASK()` is the base helper; notable groups visible here include Admin Queue registers (`I40E_PF_ATQ*`, `I40E_PF_ARQ*`), NVM registers (`I40E_GLNVM_GENS`, `I40E_GLNVM_FLA`, `I40E_GLNVM_SRCTL`, `I40E_GLNVM_SRDATA`), GPIO/PTP registers (`I40E_GLGEN_GPIO_*`, `I40E_PRTTSYN_*`), interrupt control (`I40E_PFINT_*`, `I40E_QINT_*`), and many queue/statistics/DCB definitions.
- Dependencies: not standalone in practice, because it assumes kernel integer typedefs like `u32`; it is consumed by C files through register read/write helpers and bitfield helpers such as `FIELD_GET`.
- Integration role: this header is the hardware contract for the driver. `i40e_nvm.c` and `i40e_ptp.c` both depend directly on the address and bit semantics declared here, so mistakes here would corrupt device programming rather than just local logic.
- Risks: the visible file contains duplicate/repeated definitions (`I40E_GLNVM_FLA`, `I40E_GLNVM_ULD`, `I40E_PRTQF_FD_INSET`, `I40E_VFQF_HLUT_MAX_INDEX`), which is tolerated by identical macro redefinition but is maintenance noise; the header is mechanically dense and easy to misuse because many fields are raw shifts without typed wrappers.
- Study notes: indexed macros like `REG(_i)` and `REG(_i, _j)` are essential for understanding queue, timer, and statistics register banks. When reading call sites, combine these macros with `FIELD_GET`/mask constants to reconstruct the actual hardware layout.
