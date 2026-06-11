# Research: sources/elfutils/tests/run-strip-reloc-self.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-strip-reloc-self.sh`
Purpose: self-tests relocation-preserving strip behavior on elfutils’ own `strip` binary and object, with extra coverage for compressed/uncompressed copies of `strip.o`. Important configuration: sources `strip-reloc-subr.sh`, runs `runtest` on `${abs_top_builddir}/src/strip` with flag `0` and `strip.o` with `1`, skips bitcode, then uses `elfcompress -t none` and `-t zlib --force` before rerunning `runtest`. Dependencies are `strip`, `strip.o`, `elfcompress`, and helper functions. Integration role: regression for ET_REL relocation handling under self-hosted conditions and section compression. Risk/study note: the ET_EXEC vs ET_REL distinction is explicit and central to the expected behavior.
