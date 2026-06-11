# Research: sources/bpf-next/include/linux/mtd/rawnand.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/rawnand.h`
- Purpose: main raw NAND chip/controller API, mixing modern operation parser support with legacy interfaces.
- Key symbols: command/status constants, option bits, `struct nand_parameters`, ECC capability descriptors, timing structs/configs, operation instruction/subop/parser machinery, `struct nand_controller`, legacy hooks, `struct nand_chip`, and the public raw NAND helper prototypes.
- Dependencies/integration: extends generic `nand.h` into raw bus protocols, ONFI/JEDEC parsing, bad-block management, controller attach/exec_op flows, and legacy command-based drivers. Risk/study notes: this header is transitional and explicitly marks `struct nand_legacy` as deprecated; reading a driver requires distinguishing new `exec_op`/parser-based paths from old `cmdfunc`/IO_ADDR paths.
