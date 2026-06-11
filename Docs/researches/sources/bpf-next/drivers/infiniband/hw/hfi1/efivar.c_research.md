# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/efivar.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/efivar.c`
- Purpose: reads EFI variables used by the driver, specifically HFI1 variables named from the PCI address plus a suffix.
- Important symbols/config: fixed HFI1 EFI GUID `HFI1_EFIVAR_GUID`; internal `read_efi_var()` wrapper over `efi.get_variable()`; `read_hfi1_efi_var()` builds names like `dddd:bb:dd.f-kind` and retries with uppercase prefix.
- Dependencies: Linux EFI runtime services, `string_upper()`, PCI topology from `dd->pcidev`.
- Integration role: auxiliary configuration ingestion path for per-device firmware/platform data.
- Risks: `EFI_DATA_SIZE` is fixed at 4096 and larger variables are not handled via a retry-on-`EFI_BUFFER_TOO_SMALL` path; all non-success/non-not-found statuses collapse to `-EINVAL`, losing detail.
- Study notes: useful mainly for boot/runtime configuration provenance; pair it with whichever caller consumes the returned blob.
