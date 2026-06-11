# Research: sources/bpf-next/arch/x86/platform/intel/iosf_mbi.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel/iosf_mbi.c`
Global IOSF sideband mailbox driver plus PMIC I2C bus arbitration helpers and optional debugfs raw access. Important symbols are `iosf_mbi_{read,write,modify}()`, the singleton `mbi_pdev`, PMIC semaphore/arbitration state (`iosf_mbi_block_punit_i2c_access()` etc.), and the PCI ID table carrying semaphore addresses. Risks are global-singleton design, long polling/timeouts around PMIC semaphore ownership, and the need for exact notifier/QoS balancing to avoid hangs during concurrent P-Unit and kernel PMIC traffic.
