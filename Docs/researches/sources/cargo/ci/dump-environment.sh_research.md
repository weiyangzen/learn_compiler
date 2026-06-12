# Research: sources/cargo/ci/dump-environment.sh

## Purpose
This script prints environmental diagnostics for CI runs. It is used to capture the runner's variables, disk usage, CPU, and memory information when debugging platform-specific test failures.

## Important APIs/Data Structures
- Uses `set -euo pipefail` plus `IFS=$'\\n\\t'` for safer shell behavior.
- Prints `printenv | sort`, `df -h`, and either macOS hardware info or Linux `/proc` data.

## Control Flow
- Emits a section header for environment variables and prints them in sorted order.
- Emits disk usage.
- Branches on `OSTYPE`: macOS uses `system_profiler` and `sysctl`; other systems read `/proc/cpuinfo` and `/proc/meminfo`.
- Uses `|| true` around diagnostic commands so data collection failures do not abort the script.

## Dependencies
- Depends on standard shell utilities and platform-provided introspection commands or procfs.
- Assumes `OSTYPE` is set meaningfully by the shell environment.

## Integration Points
- Invoked near the top of the `test` job in the main CI workflow.
- Produces log context that helps explain later test behavior or resource-related failures.

## Risks
- Environment dumps can expose sensitive values if secrets are not masked by GitHub.
- Output volume can be large, especially on Linux when dumping `/proc/cpuinfo`.

## Test/Build Signals
- This script does not validate code, but successful execution confirms the runner environment is introspectable.
- The emitted logs are the signal consumed by humans during CI debugging.
