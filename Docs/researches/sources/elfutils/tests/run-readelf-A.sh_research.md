# Research: sources/elfutils/tests/run-readelf-A.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-A.sh`
Purpose: validates `readelf -A` object-attribute decoding for ARM `.ARM.attributes` and GNU `.gnu.attributes` on PowerPC and SPARC.

Important symbols/configuration: fixtures `testfilearm`, `testfileppc32attrs.o`, `testfilesparc64attrs.o`, `testfileppc64attrs.o`; expected attributes include ARM EABI tags and GNU target-specific attributes like `GNU_Power_ABI_Vector` and `GNU_Sparc_HWCAPS`.

Dependencies/integration: depends on `src/readelf` and prebuilt object fixtures. Integration role is architecture-specific attribute note decoding.

Risks/study notes: strong coupling to target-specific attribute tables. Good study material for how readelf names and formats non-DWARF metadata.
