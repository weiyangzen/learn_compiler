# Research: sources/bpf-next/include/dt-bindings/input/input.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/input/input.h`
Purpose: common input-binding helpers; symbols: includes `linux-event-codes.h` and defines packed `MATRIX_KEY(row,col,code)` as `row<<24 | col<<16 | code`; deps: `linux-event-codes.h`; role: DTS-side encoding of matrix keymaps; risk/study note: rows/cols are truncated to 8 bits and keycodes to 16 bits.
