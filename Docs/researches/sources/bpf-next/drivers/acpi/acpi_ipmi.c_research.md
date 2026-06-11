# Research: sources/bpf-next/drivers/acpi/acpi_ipmi.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_ipmi.c`
- Purpose: implements ACPI IPMI OperationRegion support by routing AML-originated IPMI requests through the kernel IPMI stack.
- Important symbols: `struct acpi_ipmi_device`, `struct acpi_ipmi_msg`, global `driver_data`, request/response buffer format `struct acpi_ipmi_buffer`, watcher callbacks `ipmi_register_bmc()/ipmi_bmc_gone()`, `acpi_ipmi_space_handler()`, and exported `acpi_wait_for_acpi_ipmi()`.
- Dependencies/integration: binds ACPICA address-space handling (`ACPI_ADR_SPACE_IPMI`) to IPMI SMI watcher discovery, IPMI user interfaces, completions, and per-request message tracking lists.
- Risks/study notes: concurrency and lifetime are nontrivial because outstanding messages outlive the AML caller until completion. Two visible logic points merit scrutiny: `ipmi_bmc_gone()` matches `!= iface` rather than `== iface`, and `ipmi_msg_handler()` assigns `msg->recv_type = IPMI_RESPONSE_RECV_TYPE` before checking it.
