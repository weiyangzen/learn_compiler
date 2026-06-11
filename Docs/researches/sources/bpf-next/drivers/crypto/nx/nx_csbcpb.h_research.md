# Research: sources/bpf-next/drivers/crypto/nx/nx_csbcpb.h

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx_csbcpb.h`
Purpose: packed hardware layout definitions for NX coprocessor parameter/status blocks and mode/key-size constants. Important symbols: per-mode CPB structs (`cop_symcpb_aes_*`, `cop_symcpb_sha*`), `struct cop_parameter_block`, `struct cop_status_block`, `struct nx_csbcpb`, FDM/key-size/digest-size macros, mode IDs, function-code IDs, and property-slot indices. Dependencies/integration: every NX algorithm file programs fields in these packed layouts directly, so this header is effectively the software ABI to hardware/hypervisor interfaces. Risks/study notes: packed layout and shared unions mean field offsets are correctness-critical; helper macros mutate bitfields in place rather than assigning whole bytes, so callers depend on prior zeroing.
