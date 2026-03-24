// Minecraft Bedrock Edition - 20 CPS Auto Clicker
// Toggle with R2
// Hair Trigger on L1

bool autoclick = FALSE;

main {

    // Hair trigger for L1
    if(get_val(PS5_L1) > 0) {
        set_val(PS5_L1, 100);
    }

    // Toggle autoclicker when R2 is pressed
    if(event_press(PS5_R2)) {
        autoclick = !autoclick;
    }

    // Run autoclicker when enabled
    if(autoclick) {
        combo_run(AUTOCLICK);
    }
}

combo AUTOCLICK {
    set_val(PS5_R2, 100);
    wait(25);
    set_val(PS5_R2, 0);
    wait(25);
}
