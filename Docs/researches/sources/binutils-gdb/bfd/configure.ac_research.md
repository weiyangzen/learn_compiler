# Research: sources/binutils-gdb/bfd/configure.ac

Source group: `group-000094-be7a318e365e`
Grouped report: `Docs/researches/groups/group-000094-be7a318e365e_research.md`

## `sources/binutils-gdb/bfd/configure.ac`
Purpose: top-level Autoconf recipe for `bfd`, driving host/target probing, feature defines, backend selection, corefile support, and generated make/config headers. Important symbols/config: `--enable-64-bit-bfd`, `--enable-targets`, `--enable-64-bit-archive`, `--with-mmap`, `--enable-separate-code`, `DEBUGDIR`, `TDEFINES`, `bfd_backends`, `bfd_machines`, `COREFILE`, `bfd_file_ptr`, and many `AC_DEFINE`s such as `USE_SECUREPLT`, `DEFAULT_LD_Z_SEPARATE_CODE`, `USE_MMAP`. Dependencies/integration: pulls in `version.m4`, `development.sh`, `configure.host`, `config.bfd`, libtool, gettext, zlib/zstd, and target-vector-to-`.lo` mappings that decide which backend/object files are built into libbfd. Risks/study notes: this is a large hand-maintained case table with quoting/sed shell tricks, so target drift, duplicate vector handling, and host/corefile special cases are the main maintenance hazards; follow the flow `target -> config.bfd -> selvecs/selarchs -> tb/ta -> substitutions`.
