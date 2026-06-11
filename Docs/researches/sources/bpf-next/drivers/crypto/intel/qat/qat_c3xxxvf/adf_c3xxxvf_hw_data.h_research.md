# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.h`
Minimal VF constant header. It defines fixed BARs, masks, one-bank/one-engine topology, and exposes init/cleanup prototypes. Consumers are the VF probe code and any shared gen2 VF logic. Study note: TX mask `0xFF` paired with only one bank reflects ring-level, not bank-count, semantics.
