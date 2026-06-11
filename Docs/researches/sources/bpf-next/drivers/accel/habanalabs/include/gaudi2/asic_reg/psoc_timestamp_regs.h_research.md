# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_timestamp_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_timestamp_regs.h`
Purpose: address map for the `PSOC_TIMESTAMP` block, likely an always-on or PSOC-local counter/timestamp peripheral.

Important symbols/configuration: core counter registers are `CNTCR`, `CNTSR`, `CNTCVL`, `CNTCVU`, and `CNTFID0`, followed by `PIDR*` and `CIDR*` identification registers. The split low/high counter value registers imply a 64-bit counter exposed as two 32-bit MMIO reads.

Dependencies: this file is standalone in the prompt; no matching masks header is provided here, so field decoding must come from other code or architecture knowledge not shown.

Integration role: gives firmware/driver code a fixed location for timestamp/counter reads, enable/status checks, and peripheral identification.

Risks: multiword counter reads are race-prone unless the caller uses a stable read sequence. Without masks in this subset, consumers must avoid guessing field encodings.

Study notes: `PIDR*`/`CIDR*` strongly resemble ARM-style peripheral ID blocks, so the driver may use this area both for timing and for hardware sanity checks.
