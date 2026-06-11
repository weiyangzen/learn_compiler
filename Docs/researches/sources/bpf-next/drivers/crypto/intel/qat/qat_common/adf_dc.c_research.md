# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dc.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dc.c`
Generic compression context template builder. It fills a pair of `icp_qat_fw_comp_req` templates for compression and decompression, delegating hardware-specific block construction to `GET_DC_OPS(accel_dev)->build_comp_block/build_decomp_block`. Dependencies are the compression firmware request layout and per-hardware DC ops. Integration role: shared compression datapath setup above generation-specific request encoding. Risk note: algorithm support is only as complete as the device-specific builders; this shared layer always emits stateless session flags and copies the first template to build the second.
