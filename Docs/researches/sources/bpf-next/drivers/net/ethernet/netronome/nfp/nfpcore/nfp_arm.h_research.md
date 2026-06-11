# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_arm.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_arm.h`
- Purpose: register and address-map definition header for ARM-side NFP spaces and BAR control CSRs.
- Important symbols/configuration: fixed offsets for ARM queue/IM/EM/GCSR/MPCORE/PL310 regions; detailed bitfield macros for bulk, expansion, and explicit BAR programming; helper CSR composition macros like `NFP_ARM_GCSR_EXPL2_CSR()` and `NFP_ARM_GCSR_BULK_CSR()`.
- Dependencies/integration: used by CPP core code when talking to ARM/GCSR spaces and when reasoning about address translation/register layouts. It is ABI-critical because field encodings must exactly match hardware.
- Risks/study notes: this file is pure hardware contract. Any wrong shift/mask would silently misprogram registers, so it is a good reference when auditing ARM/explicit access paths.
