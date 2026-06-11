# Research: sources/bpf-next/drivers/soc/fsl/qe/Makefile

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/Makefile`
- QE build manifest mapping Kconfig selections to object files.
- Important mappings: base QE support is `qe.o qe_common.o qe_ic.o qe_io.o` under `CONFIG_QUICC_ENGINE`; feature objects like `tsa.o`, `qmc.o`, `ucc*.o`, `qe_tdm.o`, `usb.o`, `gpio.o`, and `qe_ports_ic.o` are conditionally included.
- Depends directly on the Kconfig symbols from the same directory. Integration role is the final object composition boundary for this subsystem.
- Study note: `qe_common.o` is built either for `CONFIG_QUICC_ENGINE` or `CONFIG_CPM`, so common MURAM code is shared beyond pure QE builds.
