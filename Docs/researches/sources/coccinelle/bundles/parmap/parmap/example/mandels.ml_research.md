# Research: sources/coccinelle/bundles/parmap/parmap/example/mandels.ml

## Purpose
Demonstrates Parmap by rendering the Mandelbrot set with a Graphics UI and a forked compute backend that parallelizes row evaluation.

## Important APIs/Data Structures
- Mutable rendering parameters: `n`, `res`, `scale`, `ofx`, `ofy`.
- `pixel` computes one image row from a task triple.
- `tasks` is a prebuilt list of row jobs.
- IPC protocol `signal = Compute (...) | Exit` sent through Unix pipes with `Marshal`.

## Control Flow
The parent process opens the UI and handles zoom/refinement events. A forked child waits for `Compute` messages, runs `Parmap.parmap ~ncores ~chunksize pixel (Parmap.L tasks)`, marshals results back, and the parent draws the returned lines.

## Dependencies
Uses `Graphics`, `Unix`, `Marshal`, and `Parmap`.

## Integration Points
Serves as an end-to-end example of Parmap with process-based parallelism, GUI interaction, and explicit worker orchestration around the library.

## Risks
The example uses large marshaled data and a manually forked helper process, so resource usage and failure handling are intentionally rough. Hardcoded `ncores=4` and coarse task construction limit portability and performance tuning.

## Test/Build Signals
No automated assertions are present. Success is interactive: the window opens, redraws complete, and zoom/refinement commands continue to work without deadlock or crash.
