# Research: sources/bpf-next/include/linux/memstick.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memstick.h`
Full subsystem header for Sony MemoryStick/MemoryStick Pro. It includes packed wire-register structs, TPC and command enums, host/device/driver/request objects (`memstick_request`, `memstick_dev`, `memstick_host`, `memstick_driver`), capability bits, and host-driver orchestration APIs for request submission, media detection, suspension, and RW register setup.
Dependencies are workqueues, scatterlists, completions, and the device model. Integration role is both protocol ABI and driver framework; main risks are packed-layout and endianness assumptions, async request sequencing via host/card callbacks, and handling multiple bus modes (`SERIAL`, `PAR4`, `PAR8`) and card categories correctly.
