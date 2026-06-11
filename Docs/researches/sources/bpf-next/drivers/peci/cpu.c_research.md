# Research: sources/bpf-next/drivers/peci/cpu.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/cpu.c`
Purpose: common PECI CPU helper/aggregation driver. It exports reusable read helpers and registers auxiliary devices for CPU-related subfunctions.

Important symbols/configuration: exported helpers `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, `peci_ep_pci_local_read()`, and `peci_mmio_read()` all wrap request constructors from `request.c`, check `peci_request_status()` where applicable, read decoded data, and free the request. `peci_cpu_probe()` stores `struct peci_cpu` and registers auxiliary devices named `cputemp.<id>` and `dimmtemp.<id>`, where `<id>` comes from `peci_device_id.data` such as `hsx`, `icx`, `spr`, `emr`.

Dependencies: PECI core/device types, request helpers, Linux auxiliary bus, and the `peci_device_id` matching table.

Integration role: binds to detected PECI CPU devices by x86 vendor-family-model and fans out higher-level services through auxiliary devices for specialized consumers.

Risks: auxiliary-device creation failures are downgraded to warnings, so partial functionality is expected; helper APIs expose only read paths shown here, not writes.

Study notes: this file is thin by design. The real protocol construction lives in `request.c`; this layer mainly provides stable exported symbols and topology for subdrivers.
