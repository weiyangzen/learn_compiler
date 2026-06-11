# Research: sources/bpf-next/drivers/acpi/acpica/evxfregn.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evxfregn.c`
- Purpose: exported address-space/operation-region handler management APIs.
- Important symbols: `acpi_install_address_space_handler_internal()` validates a device handle, installs a space handler via `acpi_ev_install_space_handler()`, and optionally runs `_REG` methods; public wrappers differ only in whether `_REG` runs immediately; `acpi_remove_address_space_handler()` locates the matching handler object, detaches all bound regions with `acpi_ev_detach_region(..., TRUE)`, unlinks the handler, and drops its reference; `acpi_execute_reg_methods()` explicitly runs `_REG` over a subtree/depth.
- Dependencies: namespace mutex/validation, attached-object lookup, region handler/REG execution helpers from `acevents`.
- Integration role: external API for host code that wants to own an ACPI address space such as system memory, I/O, GPIO-like spaces handled elsewhere in ACPICA.
- Risks: `_REG` execution is intentionally coupled to handler install unless the `_no_reg` variant is used; handler removal tears down region associations before freeing the handler object, so ordering matters for correctness.
- Study notes: this file is a thin exported wrapper layer; most policy lives in `acpi_ev_install_space_handler`, `acpi_ev_detach_region`, and `_REG` execution helpers.
