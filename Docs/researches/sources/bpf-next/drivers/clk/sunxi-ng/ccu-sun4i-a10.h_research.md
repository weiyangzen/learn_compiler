# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun4i-a10.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun4i-a10.h`
Shared numbering header for the A10/A20 CCU driver. It imports A10 and A20 dt-binding clock headers plus A10 reset bindings, then defines local index aliases for nontrivial exported/internal clocks and separate `CLK_NUMBER_SUN4I`/`CLK_NUMBER_SUN7I` limits.

The important detail is that some clocks are “exported” from common clock code and therefore skipped in the local numbering comments; this header documents those holes explicitly. Integration role is to keep the two onecell tables in `ccu-sun4i-a10.c` aligned with their respective DT ABIs. Risk is subtle numbering drift because one file serves two SoCs with different exported endpoint counts. Study note: the comments about exported ranges are more informative than the raw defines.
