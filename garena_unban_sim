#!/usr/bin/env python3
"""
Garena Unban Server Simulation (Local Demo)
Repo: garina.unban.server.1

This script simulates a professional-looking unban process
for demonstration purposes only. It does NOT connect to
any external server or modify any real account.
"""

import time
import sys
import random
from pathlib import Path

# === CONFIGURATION ===
STEPS_FULL = [
    "Initializing secure session (local simulation)",
    "Validating account metadata",
    "Requesting audit logs (simulation)",
    "Verifying anti-cheat flags",
    "Constructing appeal payload (local only)",
    "Submitting appeal to simulated review queue",
    "Applying manual override (demo step)",
    "Finalizing status change (simulated)"
]

STEPS_SHORT = [
    "Quick init (local)",
    "Check recent activity (sim)",
    "Queue for review (sim)",
    "Finalize (sim)"
]

PROGRESS_BAR_LEN = 30  # characters for terminal progress bar

# === FUNCTIONS ===
def print_progress(percent):
    filled_len = int(PROGRESS_BAR_LEN * percent // 100)
    bar = "█" * filled_len + "-" * (PROGRESS_BAR_LEN - filled_len)
    print(f"\r[{bar}] {percent:.0f}%", end="", flush=True)

def simulate_steps(steps):
    print("\n")
    total = len(steps)
    for idx, step in enumerate(steps, 1):
        print(f"[INFO] {step} ...", end="")
        # simulate work
        for i in range(5):
            print(".", end="", flush=True)
            time.sleep(random.uniform(0.1,0.3))
        print(" done")
        print_progress((idx / total) * 100)
        time.sleep(0.2)
    print("\n[INFO] Simulation complete.\n")

def generate_report(user_id, username, presenter, steps):
    report_file = Path(f"simulation_report_{user_id}.txt")
    with report_file.open("w") as f:
        f.write("=== UNBAN SIMULATION REPORT ===\n")
        f.write("This is a local-only demonstration. No real server contacted.\n")
        f.write(f"Entered ID: {user_id}\n")
        f.write(f"Username: {username}\n")
        f.write(f"Presenter: {presenter}\n")
        f.write("Steps executed:\n")
        for s in steps:
            f.write(f"- {s}\n")
        f.write("Result: UNLOCK (SIMULATION)\n")
        f.write(f"Completed at: {time.asctime()}\n")
    return report_file

# === MAIN PROGRAM ===
def main():
    print("=== Garena Unban Simulation (Local Demo) ===")
    print("Important: This script is safe, local-only, for presentation.\n")
    
    user_id = input("Enter in-game ID (numeric): ").strip()
    username = input("Enter username: ").strip()
    presenter = input("Presenter / Demo name: ").strip()
    
    mode = ""
    while mode not in ["1","2"]:
        mode = input("Select simulation mode: [1] Full  [2] Short : ").strip()
    
    steps = STEPS_FULL if mode=="1" else STEPS_SHORT
    
    simulate_steps(steps)
    
    report_file = generate_report(user_id, username, presenter, steps)
    
    print("\n" + "="*40)
    print("UNLOCK (SIMULATION COMPLETE)")
    print("="*40)
    print(f"Simulation report saved as: {report_file.resolve()}\n")
    
    print("You can now upload this repo to GitHub and run in Termux safely.\n")

if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        print("\n[INFO] Simulation interrupted by user. Exiting.")
        sys.exit(0)
