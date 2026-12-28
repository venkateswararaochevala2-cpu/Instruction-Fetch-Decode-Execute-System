# Instruction Fetch, Decode and Execute System

Interactive browser simulator for the revised CircuitVerse project, **CPU_Simple_Presentation.cv**. Open index.html to run the simulator. No build step is required.

The live datapath follows the four labelled sections A. Inputs, B. Fetch and Decode, C. Execute and Store, D. Output. Named tunnels, register values and selected MUX paths show the current CPU state. The five physical LEDs are FETCH, DECODE, EXECUTE, HALT and CARRY. Internal signal diagnostics show OPC, OPD, B, ACC, SUB, ARITH, OP, ALU_Y, ALU_C and CAR.

The circuit archive includes Main, Fetch_Unit, Control_Unit, ALU and Full_Adder with the revised labels and pin connections. Download CPU_Simple_Presentation.cv and open it in CircuitVerse to inspect the source.

ROM and EEPROM values are extracted from the updated CircuitVerse project in circuit-data.js. The original ROM finishes with ACC = 11 after 30 clocks. A pin-net comparison confirmed all retained component connections and configuration values match the former circuit.

[Interactive presentation](https://instruction-fetch-decode-execute-sy-psi.vercel.app/)
