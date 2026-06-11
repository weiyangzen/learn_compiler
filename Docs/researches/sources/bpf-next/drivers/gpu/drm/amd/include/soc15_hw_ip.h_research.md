# Research: sources/bpf-next/drivers/gpu/drm/amd/include/soc15_hw_ip.h

Source group: `group-001576-7c946c918e15`
Grouped report: `Docs/researches/groups/group-001576-7c946c918e15_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/soc15_hw_ip.h`
- Purpose: Defines numeric hardware block IDs for SOC15-era AMD IPs. This is an identifier catalog, not a behavior definition.
- Important symbols/configuration: `MP1_HWID`, `GC_HWID`, `MMHUB_HWID`, `ATHUB_HWID`, `HDP_HWID`, `SDMA0_HWID`, `SDMA1_HWID`, `DF_HWID`, `UMC_HWID`, `USB_HWID`, `MP0_HWID`, and many others. `VCN_HWID` is aliased to `UVD_HWID`, showing naming compatibility rather than a distinct numeric ID.
- Dependencies: Standalone macro header. It does not include types or declarations beyond preprocessor constants.
- Integration role: Provides stable numeric IDs for matching firmware, interrupt, register-discovery, or block-routing code against specific IP units. It complements offset tables like `sienna_cichlid_ip_offset.h` by naming the block identity while other headers supply addresses.
- Risks: IDs are raw integers with no enum type safety. Aliases like `VCN_HWID == UVD_HWID` can hide generational rename issues if code assumes semantic distinction from the symbol name alone.
- Study notes: Read this as a lookup vocabulary. The interesting part is not the values themselves but which modern blocks are aliases versus distinct IDs.
