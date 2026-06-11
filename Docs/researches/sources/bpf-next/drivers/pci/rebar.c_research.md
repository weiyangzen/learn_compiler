# Research: sources/bpf-next/drivers/pci/rebar.c

Source group: `group-002963-c3b396b5afd7`
Grouped report: `Docs/researches/groups/group-002963-c3b396b5afd7_research.md`

## `sources/bpf-next/drivers/pci/rebar.c`

Purpose: PCI core support for the PCIe Resizable BAR extended capability, including size encoding/decoding, capability discovery, current/max size queries, config-space programming, and coordination with kernel resource bookkeeping.

Important symbols/configuration:
- `PCI_REBAR_MIN_SIZE` defines the spec baseline as `1MB`.
- `pci_rebar_bytes_to_size()` and `pci_rebar_size_to_bytes()` convert between byte counts and spec-encoded REBAR sizes; the encode path rounds up to a power of two and clamps to at least `1MB`.
- `pci_rebar_init()` caches the REBAR extended capability offset in `pdev->rebar_cap`.
- `pci_rebar_find_pos()` walks REBAR control blocks, including SR-IOV VF REBAR via `pci_iov_vf_rebar_cap()` and `pci_resource_num_to_vf_bar()`.
- Query/set API surface:
  - `pci_rebar_get_possible_sizes()`
  - `pci_rebar_size_supported()`
  - `pci_rebar_get_max_size()`
  - `pci_rebar_get_current_size()`
  - `pci_rebar_set_size()`
  - `pci_restore_rebar_state()`
  - `pci_resize_resource_set_size()`
  - `pci_resize_resource()`
- There is a hardcoded AMD/ATI Sapphire RX 5600 XT BAR0 capability fixup in `pci_rebar_get_possible_sizes()` for an invalid capability word.

Dependencies/integration role:
- Depends on PCI config-space helpers, SR-IOV helpers, resource APIs, and host-bridge policy via `pci_find_host_bridge(dev->bus)->preserve_config`.
- `pci_resize_resource()` is the higher-level integration point: it refuses operation if firmware resource assignments must be preserved, if memory decoding is still enabled, or if the requested size is unsupported, then delegates actual reallocation to `pci_do_resource_release_and_resize()`.
- `pci_restore_rebar_state()` reconstructs hardware REBAR state from kernel resource sizes, which ties suspend/resume or reset recovery to resource bookkeeping consistency.

Risks:
- REBAR changes are unsafe while memory decoding is enabled; the file explicitly guards this.
- Size conversion assumes power-of-two granularity and minimum 1MB; callers passing arbitrary byte counts will be rounded up, not preserved exactly.
- VF BAR resizing multiplies by total VF count in `pci_resize_resource_set_size()`, so mistakes affect aggregate SR-IOV aperture sizing.
- The AMD special-case fix means capability data may be sanitized rather than trusted raw; tooling that expects exact config-space reflection should note that.

Study notes:
- The core distinction is between “hardware capability discovery” (`*_get_possible_sizes`, `*_get_current_size`) and “kernel resource model updates” (`pci_resize_resource_set_size`, `pci_resize_resource`).
- The file only programs REBAR control registers and resource sizes; bridge window rebalance/allocation is delegated elsewhere.
