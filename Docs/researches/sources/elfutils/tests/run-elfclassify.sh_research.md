# Research: sources/elfutils/tests/run-elfclassify.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-elfclassify.sh`
- Purpose/integration: large matrix test for classification predicates over core files, objects, archives, shared libraries, executables, kernel modules, debug-only files, compressed variants, and `--any-ar-member` queries. It uses `--print` heavily to turn predicate matches into exact file lists.
- Risks/study notes: broad CLI contract coverage, but exact file lists and comments must stay synchronized with the corpus. It also mutates files in-place with `elfcompress`, so later assertions intentionally test post-compression classification behavior.
