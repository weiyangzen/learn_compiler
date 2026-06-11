# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.c`
c3xxx/gen2 hardware data population. Key logic is fuse/strap-based accelerator and AE masking, timestamp clock derivation (`get_ts_clock()`), measured clock support via `adf_dev_measure_clock()`, fixed arbiter map `thrd_to_arb_map`, SR-IOV thread configuration, and `adf_init_hw_data_c3xxx()` assigning gen2 callbacks. Dependencies are gen2 config/hw-data/pfvf helpers plus heartbeat support. Integration role is to bind older c3xxx silicon to the common core with measured clocks and gen2 admin/arbiter behavior. Risk note: AE masks are derived from both hardware fuses and software straps, so misread straps can silently change visible engine topology.
