# Research: sources/bpf-next/include/linux/peci.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/peci.h`
- Core PECI bus model: controller objects, endpoint devices, and request buffers.
- Important symbols are `PECI_REQUEST_MAX_BUF_SIZE`, `struct peci_controller_ops` with `xfer()`, `struct peci_controller`, `struct peci_device`, `struct peci_request`, and `devm_peci_controller_add()`.
- Dependencies are the device model, mutexes, and kernel types. `to_peci_controller()` and `to_peci_device()` provide the normal container conversions.
- Integration role: controller drivers implement `xfer`; PECI clients build `peci_request` TX/RX buffers against a `peci_device`; the core provides common lifetime and device-model plumbing.
- Risks and study notes: the 32-byte max request buffer is a hard interface limit here. `bus_lock` protects whole transfers, so latency or recursion inside controller `xfer()` implementations can become system-level contention points.
