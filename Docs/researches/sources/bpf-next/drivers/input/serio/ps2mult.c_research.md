# Research: sources/bpf-next/drivers/input/serio/ps2mult.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/ps2mult.c`
Purpose: serio-level multiplexer driver that turns one RS232 PS2MULT transport into separate keyboard and mouse serio child ports.  
Important symbols/configuration: framing/control bytes (`PS2MULT_ESCAPE`, selectors, session start/end); `ps2mult` tracks current input/output port and escape state; child ports write by first selecting a target and escaping control bytes when necessary.  
Dependencies/integration: binds to a parent serio device with `SERIO_RS232`/`SERIO_PS2MULT`, opens that parent through serio core, then registers two child `SERIO_8042` ports.  
Risks/study notes: protocol correctness depends on maintaining `in_port`/`out_port` state under spinlock; disconnect relies on serio core to handle child ports; good example of serio-to-serio protocol adaptation rather than hardware control.
