# Research: sources/bpf-next/include/linux/iio/imu/adis.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/imu/adis.h`
Purpose: common support library interface for ADIS16xxx-family SPI IMU drivers.  
Important symbols: `struct adis_data` describes chip-specific registers, delays, burst mode, IRQ behavior, and status decoding; `struct adis_ops` abstracts read/write/reset; `struct adis` holds runtime SPI state, lock, transfers, paging state, and DMA-safe buffers; many inline locked/unlocked register accessors and channel-definition macros (`ADIS_*_CHAN`).  
Dependencies/integration: depends on SPI, interrupt, and IIO core headers; buffer/trigger helpers are conditionally exported under `CONFIG_IIO_ADIS_LIB_BUFFER`, debugfs access under `CONFIG_DEBUG_FS`.  
Risks/study notes: this header encodes the library’s locking model very explicitly: `__adis_*` helpers are unlocked, public wrappers take `state_lock`; mixing them incorrectly is the main correctness hazard.
