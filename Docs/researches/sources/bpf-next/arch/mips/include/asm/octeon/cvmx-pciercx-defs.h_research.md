# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pciercx-defs.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pciercx-defs.h`
- Purpose: PCIe root-complex / endpoint configuration-register definitions for the `PCIERCX` block, expressed as per-register unions rather than a full memory map.
- Important symbols/configuration: macros like `CVMX_PCIERCX_CFG001`, `CFG030`, `CFG031`, `CFG034`, `CFG040`, `CFG452`, `CFG455`, `CFG515` name PCIe capability/config offsets. Unions decode standard PCIe control/status areas: device control/status, link control/status, slot/root/error reporting, and some implementation-specific filters.
- Dependencies: explicitly includes `<uapi/asm/bitfield.h>` and uses `__BITFIELD_FIELD(...)` instead of `#ifdef __BIG_ENDIAN_BITFIELD`, making layout generation depend on the kernel bitfield helper macros. Macros take `block_id` but currently ignore it and return fixed offsets only.
- Integration role: provides a cleaner PCIe capability/register ABI than the older PCI/NPI headers, likely for code that composes a base address elsewhere and then accesses typed config registers by offset.
- Risks: `block_id` being unused in every macro means address selection must happen outside this header; misuse could look correct in call sites while still targeting the wrong block. The `__BITFIELD_FIELD` style also means this file’s correctness is tightly coupled to the semantics of the included bitfield helper.
- Study notes: most registers correspond to standard PCIe capability structures, so the interesting parts are the implementation-specific ones near `CFG452`, `CFG455`, and `CFG515`, which add link-management, filtering, and training knobs beyond generic PCIe config space.
