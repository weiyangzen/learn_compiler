# Research: sources/bpf-next/drivers/peci/request.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/request.c`
Purpose: request construction/execution/decoding layer for common PECI commands and completion-code handling.

Important symbols/configuration: command constants for GetDIB/GetTemp/pkg-config/PCI/endpoint/MMIO; `peci_request_status()` maps device completion codes to Linux errors (`SUCCESS -> 0`, retry/resource codes -> `-EAGAIN`, invalid -> `-EINVAL`, many hardware faults -> `-EIO`); `peci_request_xfer_retry()` retries non-ping requests for up to `700ms` with exponential backoff and sets `PECI_RETRY_BIT` in `tx.buf[1]` on retries; exported helpers build typed requests and decode little-endian payloads via `get_unaligned_le*()`.

Dependencies: public PECI request structure from `<linux/peci.h>`, PCI address helpers/macros, unaligned access helpers, and controller `.xfer` through `peci_request_xfer()`.

Integration role: this is the protocol library used by device/core drivers and higher-level CPU helpers. It hides wire-format details and retry semantics from callers.

Risks: `peci_request_alloc()` returns `NULL` rather than `ERR_PTR`, so callers must handle that convention correctly; retry logic assumes command byte at `tx.buf[0]` and retry flag at `tx.buf[1]`, making it unsuitable for ping and format-sensitive commands outside this scheme; no DMA support yet.

Study notes: the macro-generated families (`__read_pkg_config`, `__read_pci_config_local`, `__read_ep_pci_config`, `__read_ep_mmio`) are the main API surface; trace one of them into the shared builders to understand the message layouts.
