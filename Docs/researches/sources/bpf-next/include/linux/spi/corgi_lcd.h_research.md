# Research: sources/bpf-next/include/linux/spi/corgi_lcd.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/corgi_lcd.h`
Platform-data header for the Corgi LCD/backlight support. It defines QVGA/VGA mode constants, `struct corgi_lcd_platform_data` with intensity defaults and callback hooks, and an external `corgi_lcd_limit_intensity()` control. Integration role is board-specific LCD policy and notification glue. Risk is simple but real: intensity limiting is split between static fields and runtime callback behavior, so mismatches can cause user-visible brightness inconsistencies.
