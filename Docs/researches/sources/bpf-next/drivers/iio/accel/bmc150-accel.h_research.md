# Research: sources/bpf-next/drivers/iio/accel/bmc150-accel.h

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/bmc150-accel.h`
Shared ABI/internal header for BMC150 transport drivers and the core. It defines the transport-visible `enum bmc150_type`, interrupt/trigger IDs, the central `struct bmc150_accel_data` state, and prototypes/exports for core probe/remove, PM ops, and regmap config. Dependencies are IIO types, atomics, mutexes, regulators, workqueues, and forward declarations for transport/core-private structs. Integration role: frontends allocate the core state through `devm_iio_device_alloc()`, then the core populates and uses fields like regulators, IRQ bookkeeping, buffer storage, timestamps, orientation, and ACPI secondary-device hooks. Study note: comments explicitly warn that firmware-reported device IDs are unreliable, so transport `type` is advisory rather than authoritative.
