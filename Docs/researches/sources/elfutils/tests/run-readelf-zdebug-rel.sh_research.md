# Research: sources/elfutils/tests/run-readelf-zdebug-rel.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-readelf-zdebug-rel.sh`
Purpose: checks `readelf` on relocatable objects with uncompressed, GNU-compressed, and gABI-compressed DWARF sections, on x86_64 and ppc64. Important configuration: shared golden `info.out` and `loc.out` are massaged with `sed` to swap section names/offsets for compression variants; `-U` is used for unfiltered DWARF dumps. Dependencies are `readelf`, `sed`, and six object fixtures. Integration role: verifies decompression plus relocation-aware DWARF interpretation for ET_REL inputs. Risks/study notes: offsets differ by format but semantics must stay identical; this is a good place to study how compressed-section naming affects front-end output.
