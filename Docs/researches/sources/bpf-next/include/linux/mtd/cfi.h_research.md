# Research: sources/bpf-next/include/linux/mtd/cfi.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mtd/cfi.h`
- Major CFI NOR flash header covering query structure layouts, vendor-specific PRI/extended query structs, chip/interleave configuration, command/address helpers, fixup infrastructure, and probe/query helpers.
- Important symbols: `struct cfi_ident`, `struct cfi_private`, vendor IDs/P_IDs, interleave/device-type macros, `cfi_build_cmd_addr()`, `cfi_send_gen_cmd()`, `cfi_qry_present()`, `cfi_read_pri()`, `cfi_fixup()`, `cfi_varsize_frob()`.
- Integration role: CFI probe and command-set drivers parse flash query tables using these exact packed structures and helper conversions, then build `mtd_info` instances.
- Risks/study notes: on-flash structure layout, bank width, interleave, and endianness are all intertwined. The file explicitly warns that without any `CONFIG_MTD_CFI_Ix` interleave selection, no NOR support can function.
