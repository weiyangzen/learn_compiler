# Research: sources/binutils-gdb/gas/testsuite/gas/i386/apx-nci-ndd-nf.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/apx-nci-ndd-nf.s`
Parameterized APX test using `.irp feat, f, nci, ndd, nf, nci_ndd_nf`, resetting to `generic64` and enabling prerequisite features before `.arch .apx_\feat`. It exercises new APX register/operand forms, `{nf}`/`{load}`/`{store}`/`{evex}` decorators, and the disable path `.noapx_nci_ndd_nf`; risk is feature-composition bugs rather than single-instruction encoding.
