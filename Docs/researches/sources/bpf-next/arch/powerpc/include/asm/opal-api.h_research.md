# Research: sources/bpf-next/arch/powerpc/include/asm/opal-api.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/opal-api.h`
- Purpose: firmware ABI definition for OPAL calls, return codes, tokens, enums, and data structures.
- Important symbols/config: `OPAL_*` return codes and call numbers, extensive enums for PCI/EEH/XIVE/HMI/IPMI/etc., and numerous packed/big-endian structures (`opal_msg`, `OpalHMIEvent`, PHB error data, SG lists, I2C requests, MPIPL metadata).
- Dependencies/integration: this is the wire contract between kernel and OPAL firmware; `asm/opal.h` wraps these definitions with callable C prototypes.
- Risks/study notes: endianness and structure packing are ABI-critical; token values and struct layouts must stay stable because they represent firmware interface, not just kernel-internal API.
