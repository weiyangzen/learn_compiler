# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm0_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm0_regs.h`
Purpose: auto-generated MMIO register map for Gaudi `NIC1_QM0` (`QMAN` block). It exports only `#define` constants and an include guard; there are no structs, enums, helpers, or bitfields.

Important symbols/configuration: register groups are laid out by function: `GLBL_*` for global config/status/protection/error capture, `PQ_*` for four producer queues (`_0.._3` base/size/PI/CI/config/status), `CQ_*` for five completion queues (`_0.._4` config/pointers/control/status/IFIFO count), `CP_*` for command-processor messaging, LDMA offsets, fences, barriers, debug, and current instruction state, then `ARB_*` for arbitration/credits/weights/error state, followed by `CGM_*`, `LOCAL_RANGE_*`, rate-limit config, `GLBL_AXCACHE`, indirect APB gateway registers, and final global error/mem-init registers. Base address is `0xD20000`; queue-manager-local layout extends through `mmNIC1_QM0_GLBL_MEM_INIT_BUSY` at `0xD20D00`.

Dependencies/integration role: this header depends only on the C preprocessor and is meant to be consumed by driver code that performs raw MMIO reads/writes. It is effectively ABI-like hardware metadata: other code must supply accessors and separate bit masks/field encodings.

Risks/study notes: because it is auto-generated and flat, correctness depends entirely on selecting the right instance header; using `QM0` vs another QM silently shifts all accesses. Names such as `ARB_CHOISE_*` preserve hardware-generation spelling, so grep patterns should match the typo. There are no field definitions here, so meaningful study requires pairing these offsets with code that programs queue sizes, producer/consumer indices, fence counts, and arbitration credits.
