# Research: sources/bpf-next/drivers/acpi/apei/bert.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/apei/bert.c`
Purpose: late-init support for the ACPI Boot Error Record Table, printing prior-boot CPER records and clearing their block-status fields after reporting.

Important symbols/configuration: `bert_print_all`, boot parameter handler `setup_bert_disable` for `bert_disable`, table validator `bert_check_table`, and init function `bert_init` registered via `late_initcall`. Output is capped by `ACPI_BERT_PRINT_MAX_RECORDS` and `ACPI_BERT_PRINT_MAX_LEN`.

Dependencies/integration: consumes ACPI BERT table via `acpi_get_table`, reserves its physical region with APEI resource helpers, maps it with `ioremap_cache`, and decodes records using CPER helpers like `cper_estatus_len`, `cper_estatus_check`, and `cper_estatus_print`.

Risks: deliberately prints only a bounded subset to avoid console spam; remaining data is left to sysfs consumers. It mutates firmware-provided error status blocks by zeroing `block_status` after print, matching one-time-polled semantics but making repeated inspection from the same mapped content impossible.

Study notes: init exits quietly when ACPI is disabled, BERT is absent, or boot param disables it. The control flow is a good example of APEI resource acquisition/release around a table-specific consumer.
