# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/telemetry.h

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/telemetry.h`
Public header for the PMT telemetry ABI exposed to in-kernel consumers: endpoint enumeration, registration lifetime, endpoint metadata, and 32/64-bit MMIO read helpers. It depends only on opaque `struct device`/`struct telem_endpoint` and is the stable contract between `telemetry.c` and callers; study notes: comments clearly describe error handling and ownership, though `pmt_telem_read32()`’s doc string still says “Read qwords,” which is a documentation mismatch.
