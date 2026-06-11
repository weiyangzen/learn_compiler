# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.h

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dev.h`
Purpose: public device-layer header for Intel THC, defining `struct thc_device`, interrupt enums, port enums, and exported device-control APIs.

Important symbols/configuration: `enum thc_port_type`, `enum thc_int_type`, `struct thc_device`, and declarations for PIO, interrupt, LTR, SPI, I2C sub-IP, and I2C Rx tuning helpers.

Dependencies: pulls in DMA definitions from [`intel-thc-dma.h`](#) and wake-on-touch state from [`intel-thc-wot.h`](#); also depends on core kernel types such as `struct regmap`, `struct mutex`, and wait queues.

Integration role: shared contract between THC hardware code and any higher-level touch/HID transport code. `struct thc_device` is the anchor object carrying hardware state, DMA state, wake state, and feature toggles.

Risks: `struct thc_device` mixes hardware state, DMA runtime state, suspend/restore scratch state, and feature flags in one object, so sequencing bugs can surface if callers use partially initialized instances. The header exposes mutable fields like `port_type` and `perf_limit` indirectly through APIs but does not enforce invariants itself.

Study notes: the comments are useful because they document intended semantics for wait queues and I2C feature flags; follow them when tracing IRQ-to-wakeup flows or suspend/resume save-restore paths.
