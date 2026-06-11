# Research: sources/elfutils/tests/run-test-archive64.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-test-archive64.sh`
Purpose: validates archive symbol-index parsing and `nm` output on a 64-bit archive fixture produced on s390x. Important checks are `readelf -c` index decoding and `nm -P -g` symbol listings with exact member names, addresses, and sizes. Integration role is archive-format tooling coverage rather than standalone ELF coverage; risk is hard-coded exact symbol order tied to archive creation details.
