# Research: sources/bpf-next/include/linux/posix-clock.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/posix-clock.h`
Defines the dynamic POSIX clock device model: operation table (`posix_clock_operations`), persistent clock object (`posix_clock`), per-open context (`posix_clock_context`), and register/unregister entry points. Dependencies include cdev, fs, poll, POSIX timers, and rwsem; drivers embed `struct posix_clock` and supply optional char-device methods alongside clock/time methods. Integration role is bridging clock/timer syscalls and optional file operations to driver-owned hardware clocks; risks are lifetime/zombie handling and making sure `dev->release` covers embedded private storage.
